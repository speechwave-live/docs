---
title: Emoji journey
parent: Codebase explainer
grand_parent: For developers
nav_order: 4
---

# Emoji journey

This is the core loop of the whole product: a participant taps an emoji on their phone, and a second later it's animating on the speaker's slide. Here's how that trip actually works, from the moment the page loads to the moment it lands on Google Slides.

## How the participant page gets wired up

When a participant opens <code>/t/my-talk</code>, <code>TalkLive.mount/3</code> runs twice: once for the initial HTTP render, and again once the WebSocket connects.

<div class="code-block"><span class="label">talk_live.ex</span><pre>
def mount(%{"slug" => slug}, _session, socket) do
  case Talks.get_talk_with_owner(slug) do
    nil ->
      {:ok, redirect(socket, to: "/")}

    talk ->
      if static_changed?(socket) do
        {:ok, redirect(socket, to: ~p"/t/#{talk.slug}")}
      else
        mount_talk(talk, socket)
      end
  end
end

defp mount_talk(talk, socket) do
  limit = Plans.limit(:participant_limit, talk.user.plan)
  place = if limit == :unlimited, do: :held, else: :pending

  if place == :held and connected?(socket), do: subscribe(talk)

  {:ok,
   assign(socket,
     talk: talk,
     participant_limit: limit,
     place: place,
     emojis: @emojis,
     connection_id: socket.id,
     client_id: nil,
     current_slide: 0
   )}
end
</pre></div>

<code>connected?(socket)</code> is false on the first render and true once the socket upgrades, so subscribing only when connected avoids subscribing twice. The owner's plan decides what happens next. On a plan with no participant limit the participant starts with a place (<code>place: :held</code>) and subscribes right away. On a limited plan the participant starts <code>:pending</code> and subscribes to nothing until the browser sends its anonymous UUID and <code>ParticipantPlaces</code> grants a place. A participant who is turned away sees a "This talk has reached its participant limit" panel, gets no reactions, and can't react. See [Plans and limits](/dev/explainer/plans-limits.html). Two PubSub topics get subscribed once a place is held: <code>reactions:#{slug}</code>, which this chapter is about, and <code>slides:#{slug}</code>, covered in [Slide tracking](/dev/explainer/slide-tracking.html). An unknown talk slug redirects home instead of erroring. And <code>connection_id: socket.id</code> gets set once here, then used throughout as the reaction cooldown's key.

## The reaction flow

<div class="stepper">
  <div class="stepper-header">
    <div class="stepper-title">Reaction walkthrough</div>
    <div class="stepper-dots"></div>
  </div>
  <div class="stepper-body">
    <div class="stepper-step active">
      <div class="step-title">1. React</div>
      <div class="step-diagram">
        <div class="node active">Participant's phone</div>
        <div class="arrow">→</div>
        <div class="node">TalkLive.handle_event</div>
      </div>
      <div class="step-desc"><code>phx-click="react"</code> with <code>phx-value-emoji="🔥"</code> fires over the existing WebSocket. No HTTP request involved.</div>
    </div>
    <div class="stepper-step">
      <div class="step-title">2. Reaction cooldown check</div>
      <div class="step-diagram">
        <div class="node dim">Reaction received</div>
        <div class="arrow">→</div>
        <div class="node active">ReactionCooldown.allow?</div>
      </div>
      <div class="step-desc">If the reaction arrives during the reaction cooldown, it's silently dropped. No error is shown; the client-side disabled button is the only signal. See [WebSockets](/dev/explainer/websockets.html) for how the reaction cooldown is enforced.</div>
    </div>
    <div class="stepper-step">
      <div class="step-title">3. Persist, if a session is active</div>
      <div class="step-diagram">
        <div class="node dim">Reaction cooldown passed</div>
        <div class="arrow">→</div>
        <div class="node active">Reactions.create_reaction</div>
      </div>
      <div class="step-desc">If a session is currently recording, the reaction is stored with its slide number. If not, the reaction still gets broadcast live, it just isn't saved for analytics later.</div>
    </div>
    <div class="stepper-step">
      <div class="step-title">4. Broadcast</div>
      <div class="step-diagram">
        <div class="node dim">Reaction handled</div>
        <div class="arrow">→</div>
        <div class="node active">Endpoint.broadcast!</div>
      </div>
      <div class="step-desc"><code>Endpoint.broadcast!("reactions:#{slug}", "new_reaction", %{emoji: emoji})</code> goes out to every subscriber on the topic, regardless of whether it's a LiveView or a Channel process.</div>
    </div>
    <div class="stepper-step">
      <div class="step-title">5. Back to the participant</div>
      <div class="step-diagram">
        <div class="node dim">Broadcast</div>
        <div class="arrow">→</div>
        <div class="node active">EmojiStream hook</div>
      </div>
      <div class="step-desc">TalkLive's <code>handle_info/2</code> receives the broadcast and calls <code>push_event(socket, "new_reaction", %{emoji: emoji})</code>. The EmojiStream JS hook animates it client-side.</div>
    </div>
    <div class="stepper-step">
      <div class="step-title">6. Out to the speaker</div>
      <div class="step-diagram">
        <div class="node dim">Broadcast</div>
        <div class="arrow">→</div>
        <div class="node active">ReactionChannel → Chrome extension</div>
      </div>
      <div class="step-desc">ReactionChannel, joined by the extension, receives the same broadcast and pushes it over the Channel socket. The extension's content script calls <code>spawnEmoji()</code> on the slide.</div>
    </div>
  </div>
  <div class="stepper-footer">
    <div class="step-counter">Step 1 of 6</div>
    <div class="step-btns">
      <button class="btn-step btn-prev">← Previous</button>
      <button class="btn-step btn-next">Next →</button>
    </div>
  </div>
</div>

<div class="callout">
  <div class="callout-label">Why this matters</div>
  <p><code>Endpoint.broadcast!/3</code> doesn't know or care whether a subscriber is a LiveView process or a Channel process. That single fact is what keeps <code>TalkLive.handle_event</code> completely decoupled from the extension's existence. The LiveView code would work identically if the extension didn't exist at all.</p>
</div>

## Where the code lives

<ul>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave_web/live/talk_live.ex">lib/speechwave_web/live/talk_live.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave/reaction_cooldown.ex">lib/speechwave/reaction_cooldown.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave/reactions.ex">lib/speechwave/reactions.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave/talks.ex">lib/speechwave/talks.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave_web/channels/reaction_channel.ex">lib/speechwave_web/channels/reaction_channel.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/assets/js/hooks/emoji_stream.js">assets/js/hooks/emoji_stream.js</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/assets/js/hooks/emoji_buttons.js">assets/js/hooks/emoji_buttons.js</a></li>
</ul>
