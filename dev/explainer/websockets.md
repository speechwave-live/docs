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

<div class="code-block"><span class="label">reaction_channel.ex</span><pre>
def join("reactions:" <> slug, %{"api_key" => api_key}, socket) do
  with {:talk, %Talks.Talk{} = talk} <- {:talk, Talks.get_talk_by_slug(slug)},
       {:user, %Accounts.User{} = user} <- {:user, Accounts.get_user_by_api_key(api_key)},
       {:owner, true} <- {:owner, talk.user_id == user.id},
       {:capacity, true} <- {:capacity, under_connection_limit?(user)} do
    Phoenix.PubSub.subscribe(Speechwave.PubSub, UserAuth.extension_disconnect_topic(user.id))
    send(self(), :after_join)
    {:ok, join_payload(user), assign(socket, talk: talk, user: user)}
  else
    {:talk, nil} -> {:error, %{reason: "not_found"}}
    {:user, nil} -> {:error, %{reason: "unauthorized"}}
    {:owner, false} -> {:error, %{reason: "unauthorized"}}
    {:capacity, false} -> {:error, %{reason: "capacity_reached"}}
  end
end
</pre></div>

Four checks run in order, and each one has a specific failure reason:

<table class="schema-table">
  <thead>
    <tr><th>Reason</th><th>What it means</th></tr>
  </thead>
  <tbody>
    <tr><td class="field">not_found</td><td>The talk slug doesn't match any talk</td></tr>
    <tr><td class="field">unauthorized</td><td>The API key doesn't resolve, or resolves to a user who doesn't own this talk</td></tr>
    <tr><td class="field">capacity_reached</td><td>This account already has three extension connections open at once, counted live via Presence across all of its talks. This is the connection limit, not a participant limit. See <a href="/dev/explainer/plans-limits.html">Plans and limits</a> for how limits work.</td></tr>
  </tbody>
</table>

A successful join also subscribes the channel to a per-user disconnect topic. If the owner logs out or regenerates their API key somewhere else, that topic gets a broadcast and the channel force-disconnects, pushing the extension to reconnect with a fresh key.

<code>join_payload/1</code> sends back the speaker's extension settings (reaction overlay size and fireworks), plus the extension tuning values that control how the reaction overlay is sized and animated. See [Chrome extension](/dev/explainer/chrome-extension.html#remote-config-reaction-overlay-size-and-fireworks) for what happens to that payload after it lands.

<code>check_origin: false</code> is set specifically on this socket so a <code>chrome-extension://</code> origin isn't rejected, something the LiveView socket doesn't need since browsers hit it directly.

<div class="code-block"><span class="label">endpoint.ex</span><pre>
socket "/socket", SpeechwaveWeb.UserSocket,
  websocket: [check_origin: false]
</pre></div>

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
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave/reaction_cooldown.ex">lib/speechwave/reaction_cooldown.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave_web/presence.ex">lib/speechwave_web/presence.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/assets/js/hooks/emoji_buttons.js">assets/js/hooks/emoji_buttons.js</a></li>
</ul>
