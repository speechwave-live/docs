---
title: Speaker dashboard & analytics
nav_order: 3
---

# Speaker dashboard & analytics

Your dashboard is where you manage talks, connect the Chrome extension, and
review how your audience reacted after each session.

## Your talks

The dashboard lists every talk you've created, with a form at the top for
adding a new one. Just give it a title and Speechwave generates a talk slug (you
can edit the slug if you'd like something more memorable). Select a talk from
the list to open its panel, which shows:

- **The talk URL**: the link you share with participants, labeled "URL for your
  audience:", with a button to copy it.
- **A QR code**: project it on a slide, or download it as a PNG for handouts or
  a title slide.
- **The talk slug**: labeled "Talk slug for the Chrome extension:", with its own
  copy button.

To delete a talk, select it and use the trash icon next to its name. Deleting a
talk removes all of its sessions and reactions too, so double-check before
confirming.

![Speechwave dashboard showing the Create a Talk form and a list of talks](/assets/images/screenshot-dashboard-talk-list.png){: width="700" }

## Finding your talk slug

The talk slug is the last part of your talk URL (`speechwave.live/t/<slug>`),
and it's the one piece of information the extension needs to connect to the
right talk. Select the talk in your dashboard and look for **"Talk slug for the
Chrome extension:"** in its panel. Click the copy icon next to it and paste it
straight into the extension.

![Speechwave dashboard talk panel showing the talk URL, QR code, and talk
slug for the Chrome
extension](/assets/images/screenshot-dashboard-talk-panel.png){: width="700" }

## Finding your API key

Your API key lives on the **Account Settings** page, under **Chrome Extension
API Key**. It authenticates the extension as you, so paste it in there and keep
it private. Use the copy button next to the key field to grab it without
mistyping.

Regenerating your key immediately invalidates the old one and disconnects any
extension using it. Paste the new key into the extension before it can
reconnect. See [troubleshooting](troubleshooting.html) if you have any issues.

![Speechwave Account Settings page showing the Chrome Extension API Key
field](/assets/images/screenshot-account-settings-api-key.png){: width="700" }

## Extension settings

Also on the Account Settings page, under **Extension settings**, you control
how big the reaction overlay is on your slides and whether fireworks play.
This used to be a checkbox tucked in the extension's popup. It's easier to find
here, and it applies the next time the extension connects, no update required.

Under **Reaction overlay size**, check **Use a custom size** to turn on the
**Size** slider, set as a percentage of the slide (100% covers it edge to edge).
Leave it unchecked and Speechwave uses its default size instead, which is handy
if that default ever changes. Under **Fireworks**, check or uncheck **Play
Fireworks** to turn the fireworks animation on or off. Click **Save** when
you're done.

![Speechwave Account Settings page showing the Extension settings section, with
Use a custom size checked and the Size slider at 45% under Reaction overlay
size, and Play Fireworks checked under
Fireworks](/assets/images/screenshot-account-settings-extension-settings.png){:
width="700" }

## Delete your account

At the bottom of the Account Settings page, the **Danger zone** lets you delete
your account yourself. Deleting it permanently removes your account and
everything in it: your talks, sessions, reactions and settings. You can't undo
it, and we can't recover it afterward.

Click **Delete my account…**, then type your account email exactly as shown to
confirm. The red **Delete my account** button stays disabled until what you
typed matches. When you confirm, the deletion happens immediately and you're
signed out. Deleted data is removed from our backups within 30 days.

If you can't sign in, email
[admin@speechwave.live](mailto:admin@speechwave.live) and we'll delete the
account for you.

## Sessions

Each talk panel has a Sessions list below the slug. A session is one continuous
run of that talk. It's created when you start a session from the extension and
closed when you stop it. For each session you'll see:

- Its name (you can rename it) and the date it started.
- An **Active** badge while it's still running. This clears once you stop presenting from the extension.
- Its total reaction count so far.

You can rename or delete a session from this list; deleting removes its
recorded reactions along with it. Sessions themselves are only started and
stopped from the extension. The dashboard is where you review and manage them
afterward.

## Session analytics

Click **Analytics** next to any session to see how your audience reacted.

At the top, a row of boxes summarizes the session:

- **Total reactions**: every reaction the audience sent.
- **Reacting participants**: how many different participants sent at least one reaction.
- **Top Slide**: the slide that got the most reactions.
- **Top emoji**: the emoji your audience sent most often.

A box is left out when there's nothing to show. Sessions recorded before
Speechwave started counting participants, for example, don't have reacting participants.

### Reaction timeline

Below the summary, the **Reaction timeline** is a bar chart of when the reactions
arrived. Each bar is a slice of the session, and its height is the number of
reactions in that slice. The bottom axis shows time since the session started,
as minutes and seconds. Speechwave picks the slice length for you, from 10
seconds for a short session up to 10 minutes for a long one, so you always get a
readable number of bars.

Two kinds of labels sit on top of the bars:

- **Peak: N** marks your busiest slice and how many reactions it held.
- **Slide N** marks the slice where that slide got its first reaction, so you
  can see roughly where in your talk each slide landed.

Hover over (or tap) a bar to see its time range, its reaction count, and any
slides that started in it. If labels would overlap, Speechwave hides some of
them, but the hover text always lists every slide.

Speechwave doesn't know when you changed slides, only when each slide got its
first reaction. A slide label can therefore sit a little after the moment you
actually showed the slide, and a slide that never got a reaction has no label.
General reactions, the ones with no slide number, don't get a label either.

### Slide by slide

Under the chart, the page breaks reactions down slide by slide, with a count for
each emoji your audience sent on that slide, so you can see exactly which
moments landed. Each slide's heading also shows how many different participants
reacted to it, such as "3 participants".

### Comparing sessions

If your talk has more than one session, you can also compare two sessions of
the same talk side by side, with each session's slide-by-slide breakdown shown
next to the other. That's a quick way to see how a reworked section of your
talk performed against an earlier run. Only sessions of the same talk can be
compared.

### When your audience hit the participant limit

If the free plan's participant limit turned someone away during the session, the
page says so: **"Participant limit reached 23 minutes after the session began
(8:38 PM CST)."** The first number is how far into the session it happened, and
the clock time is shown in your own time zone. Nothing appears if nobody was
turned away. See [Participant limit](#participant-limit) below for how the limit
works.

![Speechwave session analytics page showing the summary boxes, the reaction
timeline, and a slide-by-slide breakdown of
reactions](/assets/images/screenshot-session-analytics.png){: width="700" }

## Plan usage

Your dashboard shows a running summary of your plan's usage for the current
month: how many **full sessions** you've used (any session longer than 10
minutes) against your plan's monthly session limit, and the most people who can be
connected to one of your talks at once. Once you reach your monthly
session limit, you won't be able to start new sessions until the next
month begins.

## Participant limit

Your plan sets how many people can be connected to a talk **at once**. The Plan
usage box on your dashboard shows your number, and the [pricing
page](https://speechwave.live/pricing) lists the limits for every plan. Paid
plans have no participant limit.

- **It counts people connected right now**, not everyone who has ever opened the
  page. When someone leaves, their place opens up for the next person.
- **One person is one place.** The same browser open in two tabs counts once.
- **A dropped connection keeps its place for 30 seconds.** If a phone loses its
  signal for a moment and reconnects, that person doesn't lose their spot to
  someone else.
- **When a talk is full,** a new participant sees a "This talk has reached its
  participant limit" message with a **Try again** button instead of the
  reaction buttons, and they don't see the reaction stream. Pressing the button reloads the page and gets them in if a
  place has opened up.

Speechwave never tells you about this during your talk. Nothing appears on your
slides or in the extension, so you can stay focused on presenting. Afterward, the
[session analytics](#when-your-audience-hit-the-participant-limit) page shows if and when
the limit was reached.

Separately, the extension allows up to three connections per account at once,
across all of your talks. That's plenty for a laptop and a backup device, and it
keeps one account from being shared widely. If you hit it, close the extra
connection and try again. See [troubleshooting](troubleshooting.html).
