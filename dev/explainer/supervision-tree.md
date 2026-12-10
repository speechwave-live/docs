---
title: Supervision tree
parent: Codebase explainer
grand_parent: For developers
nav_order: 9
---

# Supervision tree

Every long-lived process in Elixir and OTP lives under a supervisor, and Speechwave is no exception. Here's the top level of the tree, straight from <code>Speechwave.Application</code>.

<div class="code-block"><span class="label">application.ex, :one_for_one</span><pre>
Speechwave.Application (supervisor)
├── Telemetry supervisor
├── Speechwave.Repo               (Ecto / SQLite)
├── DNSCluster                    (multi-node discovery)
├── Phoenix.PubSub                (name: Speechwave.PubSub)
├── Speechwave.ReactionCooldown   (GenServer + ETS)
├── Speechwave.ParticipantPlaces  (participant places per talk)
├── Speechwave.SignInLinkCooldown (sign-in link cooldown)
├── Speechwave.DataExportCooldown (data export cooldown)
├── Speechwave.Talks.SessionReaper          (ends expired sessions)
├── Speechwave.Accounts.SuspiciousUserReaper (deletes suspicious users)
├── SpeechwaveWeb.Endpoint        (HTTP + both WebSocket endpoints)
├── Speechwave.ReactionBatcher    (batches reactions to participant pages)
├── SpeechwaveWeb.Presence        (Chrome extension connection tracking)
└── Speechwave.DbBackup           (only in production, once storage is configured)
</pre></div>

The strategy is <code>:one_for_one</code>: if one child crashes, only that child restarts. That works here because there's no shared state between children beyond PubSub, and PubSub is itself supervised.

<div class="callout">
  <div class="callout-label">Why :one_for_one is safe here</div>
  <p>A one_for_one strategy assumes children are mostly independent. Speechwave's children fit that assumption well: ReactionCooldown, ParticipantPlaces, Presence, and DbBackup don't depend on each other, they each just do their own job and get restarted on their own if something goes wrong.</p>
</div>

## What happens when each child crashes

<table class="schema-table">
  <thead>
    <tr><th>Process</th><th>On crash</th><th>Data loss?</th></tr>
  </thead>
  <tbody>
    <tr>
      <td class="field">ReactionCooldown</td>
      <td>Restarts, its ETS table is recreated empty</td>
      <td>Reaction cooldown state is lost; everyone can react again right away. Acceptable by design.</td>
    </tr>
    <tr>
      <td class="field">ParticipantPlaces</td>
      <td>Restarts empty, so every place is forgotten</td>
      <td>Up to the plan's limit of additional people can get in until existing participants reconnect, and a deploy on a full talk can turn away someone who held a place. It fails open on purpose. See <a href="/dev/explainer/plans-limits.html">Plans and limits</a>.</td>
    </tr>
    <tr>
      <td class="field">Presence</td>
      <td>Restarts, tracked presences clear</td>
      <td>The count of extension connections resets to zero until extensions reconnect, so the per-account connection check is briefly more permissive than usual.</td>
    </tr>
    <tr>
      <td class="field">DbBackup</td>
      <td>Restarts, its timer resets</td>
      <td>No database data is lost, a snapshot just doesn't get uploaded that cycle. See <a href="/dev/explainer/db-backup.html">DB backup</a>.</td>
    </tr>
    <tr>
      <td class="field">Repo</td>
      <td>Connections are re-established</td>
      <td>Any in-flight transaction is rolled back.</td>
    </tr>
  </tbody>
</table>

The crash behavior of <code>SignInLinkCooldown</code>, <code>DataExportCooldown</code>, <code>SessionReaper</code>, <code>SuspiciousUserReaper</code>, and <code>ReactionBatcher</code> isn't covered here, since it hasn't been specifically verified against the rest of this table.

## Where the code lives

<ul>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave/application.ex">lib/speechwave/application.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave/reaction_cooldown.ex">lib/speechwave/reaction_cooldown.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave/participant_places.ex">lib/speechwave/participant_places.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave/sign_in_link_cooldown.ex">lib/speechwave/sign_in_link_cooldown.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave/data_export_cooldown.ex">lib/speechwave/data_export_cooldown.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave/talks/session_reaper.ex">lib/speechwave/talks/session_reaper.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave/accounts/suspicious_user_reaper.ex">lib/speechwave/accounts/suspicious_user_reaper.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave/reaction_batcher.ex">lib/speechwave/reaction_batcher.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave_web/presence.ex">lib/speechwave_web/presence.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave/db_backup.ex">lib/speechwave/db_backup.ex</a></li>
</ul>
