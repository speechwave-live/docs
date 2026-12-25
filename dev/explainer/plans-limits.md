---
title: Plans and limits
parent: Codebase explainer
grand_parent: For developers
nav_order: 8
---

# Plans and limits

Speechwave has three plans, the free plan, the pro plan, and the enterprise plan, and two things they gate: how many participants can be connected to a talk at once, and how many full sessions can be recorded in a month. A separate connection limit caps how many Chrome extension connections one account can have open at once.

<table class="schema-table">
  <thead>
    <tr><th>Feature</th><th>Free</th><th>Pro / Enterprise</th><th>Enforced where</th></tr>
  </thead>
  <tbody>
    <tr>
      <td class="field">People connected at once, per talk</td>
      <td>Capped, see <a href="https://speechwave.live/pricing">pricing</a></td>
      <td>Unlimited</td>
      <td><code>TalkLive</code>, using <code>ParticipantPlaces</code></td>
    </tr>
    <tr>
      <td class="field">Full sessions per month</td>
      <td>Capped, see <a href="https://speechwave.live/pricing">pricing</a></td>
      <td>Unlimited</td>
      <td>The channel's <code>start_session</code> handler</td>
    </tr>
  </tbody>
</table>

Paid plan accounts share the same unlimited treatment on both of these, so if you're comparing plans for participant limits or monthly session limits, the only real distinction is free versus paid. Current numbers live on the <a href="https://speechwave.live/pricing">pricing page</a> rather than here, since this chapter is about how the checks work, not what the thresholds happen to be today.

## Where each limit is enforced

The **participant limit** is checked when a participant opens the participant page, not when the speaker's extension connects. Once the participant's browser has sent its anonymous UUID, <code>TalkLive</code> asks <code>ParticipantPlaces.claim/4</code> for a place. If the talk is full, the participant gets a "This talk has reached its participant limit" panel with a **Try again** link, is never subscribed to the reaction stream, and their <code>react</code> events are ignored. Paid plans skip the check entirely and never call <code>ParticipantPlaces</code>.

<code>ParticipantPlaces</code> is a small GenServer that owns the places:

- **Serialized claims.** One process handles every claim, so two people can't both take the last place.
- **One person, one place.** A place is keyed by a SHA-256 of the browser's UUID (or of the LiveView's own id when the browser sends none), so a second tab or a reconnect shares it. The raw UUID never reaches the server's state.
- **A 30 second grace period.** Each LiveView connection is monitored. When the last connection for a place ends, the place is held for 30 seconds before it frees up, so a phone that briefly loses signal keeps its spot. A reconnect inside that window cancels the release, and each scheduled release carries a unique reference so a stale timer can't free a place that was claimed again.
- **Memory only.** Places live in the process, not the database, and are lost on a restart, after which the first participants to reconnect win the places.

<div class="callout">
  <div class="callout-label">Why not Presence?</div>
  <p>Presence removes an entry the moment its last process leaves, so it can't hold a place through a grace period, and counting first then tracking leaves a gap where two people can both take the last place. A GenServer that serializes claims closes both.</p>
</div>

The first time a participant is turned away during a session, <code>TalkLive</code> stores the time in <code>talk_sessions.participant_limit_hit_at</code> (later turn-aways skip the write). The speaker is never told during the talk. The [analytics page](/dev/explainer/analytics.html) shows it afterward.

The **connection limit** is separate and has nothing to do with audience size. <code>ReactionChannel.join/3</code> counts the user's live extension connections in Presence under <code>speakers:&lt;user id&gt;</code> and rejects a fourth with <code>connection_limit_reached</code>. It exists to discourage sharing one account widely, so it is the same for every plan. See [WebSockets](/dev/explainer/websockets.html) for the full join check chain.

The **monthly session limit** is checked when the extension sends a <code>start_session</code> message (see [Sessions](/dev/explainer/talk-sessions.html)). A session only counts toward that monthly total once it's run long enough to be considered "full", short recordings don't count against it.

<div class="callout">
  <div class="callout-label">Where the check fires</div>
  <p><code>start_session</code> is rejected with <code>monthly_session_limit_reached</code> once the monthly session limit is reached, and the dashboard reads the same count at page load so a speaker can see their usage before they hit the wall.</p>
</div>

## Where the code lives

<ul>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave/plans.ex">lib/speechwave/plans.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave/participant_places.ex">lib/speechwave/participant_places.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave_web/live/talk_live.ex">lib/speechwave_web/live/talk_live.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave_web/channels/reaction_channel.ex">lib/speechwave_web/channels/reaction_channel.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave_web/presence.ex">lib/speechwave_web/presence.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave/talks.ex">lib/speechwave/talks.ex</a></li>
</ul>
