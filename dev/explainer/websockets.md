---
title: WebSockets
parent: Codebase explainer
grand_parent: For developers
nav_order: 7
---

# WebSockets

Two separate WebSocket connections power Speechwave, and they don't know about each other. This chapter goes one level deeper than the [Overview](/dev/explainer/overview.html) table into how each one is set up and gated.

## The LiveView socket (/live)

This one powers the participant page and is managed entirely by Phoenix LiveView. It handles <code>phx-click</code> events going up, <code>push_event</code> going down, and the diff-based page sync that makes LiveView feel instant without a page reload.

<div class="code-block"><span class="label">endpoint.ex</span><pre>
socket "/live", Phoenix.LiveView.Socket,
  websocket: [connect_info: [session: @session_options]]
</pre></div>

## The Channel socket (/socket)

This is a bare Phoenix Channel socket, built for the Chrome extension, which isn't a web page and can't use LiveView.

<div class="code-block"><span class="label">user_socket.ex</span><pre>
defmodule SpeechwaveWeb.UserSocket do
  use Phoenix.Socket
  channel "reactions:*", SpeechwaveWeb.ReactionChannel

  def connect(_params, socket, _info), do: {:ok, socket}
  def id(_socket), do: nil
end
</pre></div>

The <code>"reactions:*"</code> pattern means the extension can attempt to join any <code>reactions:&lt;slug&gt;</code> topic at the socket level, but joining is gated much more strictly by the channel itself.

<div class="code-block"><span class="label">reaction_channel.ex (excerpt)</span><pre>
def join("reactions:" <> slug, %{"api_key" => api_key} = params, socket) do
  case Speechwave.ApiVersion.fetch(params) do
    {:ok, api_version} ->
      case authorize_join(slug, api_key) do
        {:ok, talk, user} ->
          # ...subscribe to the disconnect topic, record the API version...
          send(self(), :after_join)

          {:ok, Speechwave.ApiVersion.join_reply(join_payload(user), api_version),
           assign(socket, talk: talk, user: user, api_version: api_version)}

        {:error, reason} ->
          reject_join(reason, api_version)
      end

    {:error, {:unsupported, declared}} ->
      reject_join("unsupported_api_version", declared)
  end
end

defp authorize_join(slug, api_key) do
  with {:talk, %Talks.Talk{} = talk} <- {:talk, Talks.get_talk_by_slug(slug)},
       {:user, %Accounts.User{} = user} <- {:user, Accounts.get_user_by_api_key(api_key)},
       {:owner, true} <- {:owner, talk.user_id == user.id},
       {:capacity, true} <- {:capacity, under_connection_limit?(user)} do
    {:ok, talk, user}
  else
    {:talk, nil} -> {:error, "not_found"}
    {:user, nil} -> {:error, "unauthorized"}
    {:owner, false} -> {:error, "unauthorized"}
    {:capacity, false} -> {:error, "connection_limit_reached"}
  end
end
</pre></div>

The [API version](#api-versions) is checked first. Then four more checks run in order: the talk exists, the API key belongs to a user, that user owns the talk, and they're under the connection limit. A join that fails gets one of these reasons:

<table class="schema-table">
  <thead>
    <tr><th>Reason</th><th>What it means</th></tr>
  </thead>
  <tbody>
    <tr><td class="field">unsupported_api_version</td><td>The client declared an API version the server doesn't support</td></tr>
    <tr><td class="field">not_found</td><td>The talk slug doesn't match any talk</td></tr>
    <tr><td class="field">unauthorized</td><td>The API key doesn't resolve, or resolves to a user who doesn't own this talk</td></tr>
    <tr><td class="field">connection_limit_reached</td><td>This account already has three extension connections open at once, counted live via Presence across all of its talks. This is the connection limit, not a participant limit. See <a href="/dev/explainer/plans-limits.html">Plans and limits</a> for how limits work.</td></tr>
  </tbody>
</table>

A successful join also subscribes the channel to a per-user disconnect topic. If the owner logs out or regenerates their API key somewhere else, that topic gets a broadcast and the channel force-disconnects, pushing the extension to reconnect with a fresh key.

<code>join_payload/1</code> sends back the speaker's extension settings (reaction overlay size and fireworks), plus the extension tuning values that control how the reaction overlay is sized and animated. See [Chrome extension](/dev/explainer/chrome-extension.html#remote-config-reaction-overlay-size-and-fireworks) for what happens to that payload after it lands.

<code>check_origin: false</code> is set specifically on this socket so a <code>chrome-extension://</code> origin isn't rejected, something the LiveView socket doesn't need since browsers hit it directly.

<div class="code-block"><span class="label">endpoint.ex</span><pre>
socket "/socket", SpeechwaveWeb.UserSocket,
  websocket: [check_origin: false]
</pre></div>

## API versions

The server can deploy at any time. The Chrome extension can't: each release goes through Chrome Web Store review, and older installs stick around after that. So the two agree on a numbered contract, the **API version**, which lets the server rename things without breaking older extensions.

The extension declares its version when it joins, next to the API key:

<div class="code-block"><span class="label">background.js</span><pre>
s.channel(`reactions:${slug}`, { api_key: apiKey, api_version: API_VERSION });
</pre></div>

A few rules keep this simple:

- **It's a whole number, separate from the extension's release number.** Extension 1.0.2 declares API version 2. Most extension releases won't change the API version.
- **No version means version 1.** Extensions released before 1.0.2 don't send <code>api_version</code>, so they keep getting the names they were built for.
- **It covers the wire format only.** That means event names, refusal reasons, and the keys in replies and payloads. Plan limits, what counts as a full session, and who can join are the same for every version.
- **An unsupported version is refused.** The server replies with <code>unsupported_api_version</code> instead of guessing the nearest match, because an extension that misreads a reply is harder to debug than one that gets a clear refusal.

These are the names that differ:

<table class="schema-table">
  <thead>
    <tr><th>Where</th><th>Version 1</th><th>Version 2</th></tr>
  </thead>
  <tbody>
    <tr><td>Refusal reason, connection limit</td><td><code>capacity_reached</code></td><td><code>connection_limit_reached</code></td></tr>
    <tr><td>Refusal reason, monthly session limit</td><td><code>session_limit_reached</code></td><td><code>monthly_session_limit_reached</code></td></tr>
    <tr><td>Join reply, <code>settings</code></td><td><code>overlay_size_percent</code></td><td><code>reaction_overlay_size_percent</code></td></tr>
    <tr><td rowspan="8">Join reply, <code>tuning</code></td><td><code>default_overlay_size_percent</code></td><td><code>default_reaction_overlay_size_percent</code></td></tr>
    <tr><td><code>min_overlay_size_percent</code></td><td><code>min_reaction_overlay_size_percent</code></td></tr>
    <tr><td><code>overlay_margin_px</code></td><td><code>reaction_overlay_margin_px</code></td></tr>
    <tr><td><code>firework_font_size_ratio</code></td><td><code>fireworks_font_size_ratio</code></td></tr>
    <tr><td><code>firework_center_x_ratio</code></td><td><code>fireworks_center_x_ratio</code></td></tr>
    <tr><td><code>firework_center_y_ratio</code></td><td><code>fireworks_center_y_ratio</code></td></tr>
    <tr><td><code>firework_spread_min_ratio</code></td><td><code>fireworks_spread_min_ratio</code></td></tr>
    <tr><td><code>firework_spread_range_ratio</code></td><td><code>fireworks_spread_range_ratio</code></td></tr>
  </tbody>
</table>

Everything else is the same in both versions. Inside the server, the channel only uses the version 2 names. <code>Speechwave.ApiVersion</code> translates them on the way out for a version 1 client, so all the version handling lives in one module.

Each successful join emits a telemetry event with the client's API version. A version can be retired once its joins have been at or near zero for 30 days. After that, clients still on it get <code>unsupported_api_version</code>.

The reasoning is in [ADR-0011](https://github.com/speechwave-live/speechwave/blob/main/docs/adr/0011-api-versions-cover-the-wire-format-only.md).

## Why PubSub connects them

<code>Endpoint.broadcast!/3</code> doesn't care whether a subscriber is a LiveView process or a Channel process, it just delivers to everyone on the topic. That's the whole trick behind [Emoji journey](/dev/explainer/emoji-journey.html): <code>TalkLive.handle_event</code> never needs to know the extension exists at all.

## Reaction cooldown

<div class="code-block"><span class="label">reaction_cooldown.ex (excerpt)</span><pre>
defmodule Speechwave.ReactionCooldown do
  use GenServer

  @cooldown_ms 3_000
  @table :reaction_cooldown

  def allow?(connection_id) do
    now = System.monotonic_time(:millisecond)

    case :ets.lookup(@table, connection_id) do
      [{^connection_id, last_at}] when now - last_at &lt; @cooldown_ms -&gt;
        false

      _ -&gt;
        :ets.insert(@table, {connection_id, now})
        true
    end
  end
end
</pre></div>

Each browser tab gets its own reaction cooldown, keyed by its connection id. A reaction sent less than three seconds after the tab's last one is silently dropped; the button's client-side disabled state and countdown are the only UX signal, but the real enforcement happens here, server-side.

<div class="callout">
  <div class="callout-label">Why ETS and not the GenServer directly?</div>
  <p>The ETS table is public and readable concurrently, so any process calls <code>allow?/1</code> directly instead of going through the GenServer's mailbox. That avoids a bottleneck when a room full of people are tapping at once. The GenServer's only job is owning the table's lifetime.</p>
</div>

<div class="callout">
  <div class="callout-label">Connection count via Presence</div>
  <p>The join-time check above is backed by <code>Presence.track/3</code>, called once a join succeeds. Each connection registers itself under <code>speakers:&lt;user id&gt;</code>, and Presence removes the entry automatically when the channel process exits. That makes <code>Presence.list("speakers:#{user.id}") |> map_size()</code> an accurate count of that user's open connections. The check and the tracking aren't atomic, so two joins in the same instant can both pass, which is fine for the connection limit, a soft limit. The participant limit is separate, enforced by <code>ParticipantPlaces</code>. See <a href="/dev/explainer/plans-limits.html">Plans and limits</a>.</p>
</div>

The emoji buttons also show the reaction cooldown on the client, a disabled state plus a visible countdown, but that's UX polish. The ETS check above is the actual enforcement.

## Where the code lives

<ul>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave_web/endpoint.ex">lib/speechwave_web/endpoint.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave_web/channels/user_socket.ex">lib/speechwave_web/channels/user_socket.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave_web/channels/reaction_channel.ex">lib/speechwave_web/channels/reaction_channel.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave/api_version.ex">lib/speechwave/api_version.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave/reaction_cooldown.ex">lib/speechwave/reaction_cooldown.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave_web/presence.ex">lib/speechwave_web/presence.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/assets/js/hooks/emoji_buttons.js">assets/js/hooks/emoji_buttons.js</a></li>
</ul>
