---
title: DB backup
parent: Codebase explainer
grand_parent: For developers
nav_order: 10
---

# DB backup

Speechwave runs on SQLite, and in production, <code>Speechwave.DbBackup</code> keeps that database backed up on a schedule. It's a GenServer, and it only starts when the right storage configuration is present, which means it never runs in local development.

## Configuration

All of the backup settings live under one key, <code>config :speechwave, Speechwave.DbBackup</code>. It has three values: <code>storage</code> (the bucket URL, bucket name and access keys), <code>req_options</code> (extra options merged into the upload request) and <code>tmp_dir</code> (where snapshots are written before upload).

<div class="code-block"><span class="label">config.exs</span><pre>
config :speechwave, Speechwave.DbBackup,
  storage: nil,
  req_options: [],
  tmp_dir: "/tmp"
</pre></div>

In production, <code>runtime.exs</code> fills in <code>storage</code> from the <code>STORAGE_*</code> environment variables, but only when <code>STORAGE_BUCKET</code> is set. The application starts <code>DbBackup</code> only if <code>storage</code> is not nil, so a missing bucket means no backups and no errors. Tests set the same key with a fake bucket and a stubbed HTTP client, so they run the same code path as production.

## The schedule

A backup runs:

- as soon as a session ends, whether the speaker stops it or it expires
- when the last good backup is an hour old
- five minutes after the app boots
- five minutes after a backup that failed

The obvious way to build the hourly part is one long timer: back up, then set a timer for an hour from now. That breaks down here, because the hosting platform suspends the server when nobody is using it. A suspended server runs no timers, so an "hourly" backup could end up many hours apart.

Instead, <code>DbBackup</code> remembers what time the next backup is due and checks the wall clock once a minute. When a visit wakes the server after a long sleep, the next check sees that the backup is overdue and runs it.

<div class="code-block"><span class="label">db_backup.ex</span><pre>
def handle_info(:check, state) do
  state = if state.now.() >= state.due_at, do: back_up(state), else: state
  schedule_check(state)
  {:noreply, state}
end
</pre></div>

Reactions matter most right after a talk, which is also when everyone leaves and the server is about to be suspended. So when a session ends, <code>Speechwave.Talks</code> calls <code>DbBackup.session_ended/0</code>. That's a cast, so the speaker never waits for the upload. If several sessions end while a backup is already running, they share the next one.

### Known limitation

Nothing runs while the server is suspended, so the copy in storage can be more than an hour old when there are no visitors. A change made just before a suspend, such as a new talk or a sign-up, isn't backed up until the next visit wakes the server. The same goes for a session the speaker never stopped. The data is still safe in the live database. It would only be lost if that database were lost before the next backup.

## How the snapshot gets taken

The backup uses SQLite's <code>VACUUM INTO</code> to produce the snapshot.

<div class="callout">
  <div class="callout-label">Why VACUUM INTO and not a file copy?</div>
  <p>A plain file copy of a live SQLite database can catch it mid-write and produce a corrupt snapshot. <code>VACUUM INTO</code> produces a consistent, compacted copy without locking the database or causing any downtime, which makes it a much safer way to snapshot a database that's actively being written to.</p>
</div>

Once the snapshot file is written, it gets uploaded to S3-compatible object storage using a signed upload. The temporary file is always deleted afterward, whether or not the upload succeeded, so a failed upload doesn't leave anything behind on disk.

Failures are caught and logged. A failed backup doesn't crash the GenServer or affect the running database in any way, it just means that snapshot didn't make it to storage, and another attempt follows five minutes later. See [Supervision tree](/dev/explainer/supervision-tree.html) for what happens if the process itself crashes.

## A second database: the deletion log

Users can delete their own accounts, and a backup still contains the data as it was when the snapshot was taken. Restoring one would bring deleted accounts back. To prevent that, every deletion writes the user's id and the time to <code>deletions.db</code>, a separate SQLite file next to the main database. It holds no email or other personal details.

The log is a separate file because a log kept inside the main database would be rolled back by a restore along with everything else. A normal restore of the main database leaves it alone. <code>DbBackup</code> snapshots it the same way and uploads it under its own key, so losing the whole volume costs only the entries added since the last backup. Only recording a deletion creates the file. If it is missing, the app doesn't create an empty one and the backup skips it, so a lost log can't overwrite the good copy in storage. Each snapshot step reports <code>:ok</code>, <code>:skip</code> or an error, which is how the backup knows to skip a missing log without treating it as a failure.

Ids older than 30 days are set to NULL when the app starts, when someone deletes an account, and at the start of every backup, leaving only the timestamp. The backup uploads the log after scrubbing, so the copy in storage doesn't hold expired ids either.

## Deleted data and backups

Deleted data stays in backups until they expire, and it is gone from all of them within 30 days.

## After a restore

After restoring the main database from a backup, and before the app takes traffic, run this from the production console:

<div class="code-block"><span class="label">iex</span><pre>
Speechwave.Accounts.reapply_recorded_deletions()
</pre></div>

It deletes again every user whose id is in the log and returns how many it removed. If the whole volume was restored from a snapshot, the log was rolled back too, so the newer copy from object storage is passed in as an extra argument and its ids are applied as well, keeping their original deletion times. A file that isn't a deletion log is rejected and left unchanged. It also raises the user id sequence to at least the highest logged id, so a new signup can't be handed an id that the log still lists.

## Manual trigger

<code>run_now/0</code> is exposed so a backup, of both databases, can be triggered on demand from IEx or a Mix task, without waiting for the schedule. It returns <code>:ok</code>, or <code>:error</code> if either backup failed.

<div class="code-block"><span class="label">iex</span><pre>
Speechwave.DbBackup.run_now()
</pre></div>

## Where the code lives

<ul>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave/db_backup.ex">lib/speechwave/db_backup.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave/deletion_log.ex">lib/speechwave/deletion_log.ex</a></li>
  <li><a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave/application.ex">lib/speechwave/application.ex</a></li>
</ul>
