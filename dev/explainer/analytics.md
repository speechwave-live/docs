---
title: Analytics
parent: Codebase explainer
grand_parent: For developers
nav_order: 13
---

# Analytics

Once a talk is over, a speaker can review how it landed: a reaction timeline, a breakdown of every slide, and how many people reacted. That review happens at <code>/sessions/:id</code>, inside the same authenticated area as the dashboard, with one extra check layered on top.

<code>SessionAnalyticsLive.mount/3</code> calls <code>Talks.get_talk!(current_scope, session.talk_id)</code>, which raises if the session's talk isn't owned by the current user. Being signed in isn't enough on its own, you specifically have to own the talk the session belongs to.

## The aggregation query

<div class="code-block"><span class="label">reactions.ex</span><pre>
def slide_reaction_totals(session_id) do
  from(r in Reaction,
    where: r.talk_session_id == ^session_id,
    group_by: [r.slide_number, r.emoji],
    select: %{slide_number: r.slide_number, emoji: r.emoji, count: count(r.id)},
    order_by: [asc: r.slide_number]
  )
  |> Repo.all()
end
</pre></div>

<code>SessionAnalyticsLive</code> groups the results by slide number and renders a bar per slide using plain Tailwind classes. Each bar's height is relative to that slide's own maximum count, so a slide with fewer total reactions still shows a readable shape rather than a flat line next to a busier one.

<div class="callout">
  <div class="callout-label">General reactions are stored as slide <code>0</code></div>
  <p>Session analytics groups general reactions under a "General" label instead of a slide, even though the database stores their slide number as <code>0</code>. They cover reactions sent before the Speaker started presenting, or any reaction where the Chrome extension's adapter couldn't read a slide number at all.</p>
</div>

## Reacting participants

Each reaction stores a participant key: a one-way hash of the session and the browser's anonymous UUID, never the UUID itself. <code>Reactions.count_reacting_participants/1</code> counts the distinct hashes for the session summary, returning <code>nil</code> when no reaction has a participant key, and <code>Reactions.slide_reacting_participant_counts/1</code> does the same per slide, so each slide heading can say "3 participants". Reactions sent before the browser's UUID arrived have no participant key and don't count toward reacting participants. Nothing in the analytics data can be linked to a person across sessions.

## The reaction timeline

The one place Speechwave does use a charting library is the **Reaction timeline**, because bucketed time series with labels are easier to describe than to hand-draw as SVG. <code>Reactions.timeline/1</code> does the work in SQL, so the browser never receives individual reactions:

- Each reaction's offset from the session start is computed in the query, and clamped at zero so a reaction stamped just before the start doesn't produce a negative bucket.
- The bucket size comes from <code>Reactions.Timeline.bucket_seconds/1</code>, which picks the smallest of 10, 15, 30, 60, 120, 300, or 600 seconds that keeps the chart at 60 bars or fewer.
- The axis ends at the last reaction, never past the session's <code>ended_at</code>, so a session that was closed hours after its last reaction doesn't stretch the chart.
- The first reaction on each slide marks where that slide starts. The extension can't tell the server when a slide changed, only the slide number attached to each reaction, so the marker is the earliest reaction for that slide. General reactions get none.
- The result is plain integers: bucket size, one count per bucket, the peak, and the slide starts. It contains no audience data.

<code>SessionAnalyticsLive</code> passes that map to the page as JSON in a <code>data-timeline</code> attribute. A colocated hook, <code>.ReactionTimeline</code>, builds the chart with [ECharts](https://echarts.apache.org) and the SVG renderer, and redraws it with a <code>ResizeObserver</code> when the container changes size. The container also carries an <code>aria-label</code> summary, such as the total and the busiest moment, for screen readers.

<div class="callout">
  <div class="callout-label">ECharts only loads on this page</div>
  <p>ECharts is a tree-shaken bundle checked in under <code>assets/vendor/</code> (production builds have no npm step). The hook loads it with a dynamic <code>import()</code>, and esbuild runs with code splitting, so it ships as its own chunk. Audience phones and every other page download the small <code>app.js</code> only.</p>
</div>

## Comparing two sessions

At <code>/sessions/:id/compare/:other_id</code>, both sessions load and render side by side. The set of slides shown is the union of slide numbers across both sessions, so a slide that got reactions in one run but not the other still shows up, rather than quietly disappearing from the comparison. The second session has to belong to the same talk as the first. Because the talk is loaded through the signed-in user, that one check also keeps other people's sessions out of the comparison.

## When the participant limit was hit

If a free-plan talk turned someone away during the session, <code>talk_sessions.participant_limit_hit_at</code> holds the time of the first turn-away. The page shows it as a relative time computed on the server ("23 minutes after the session began") plus a clock time in a <code>&lt;time&gt;</code> element. A small colocated hook, <code>.LocalTime</code>, rewrites that element into the speaker's own time zone in the browser. The server-rendered text is labelled UTC, so a speaker without JavaScript still sees a correct time. See [Plans and limits](/dev/explainer/plans-limits.html).

## Route placement

<div class="code-block"><span class="label">router.ex</span><pre>
live "/sessions/:id",                  SessionAnalyticsLive, :show
live "/sessions/:id/compare/:other_id", SessionAnalyticsLive, :compare
</pre></div>

Both routes sit inside the same authenticated live_session as the rest of the speaker-facing app.

## Where the code lives

<ul>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave_web/live/session_analytics_live.ex">lib/speechwave_web/live/session_analytics_live.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave/reactions.ex">lib/speechwave/reactions.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave/reactions/timeline.ex">lib/speechwave/reactions/timeline.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave/talks.ex">lib/speechwave/talks.ex</a></li>
</ul>
