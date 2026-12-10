---
title: Troubleshooting & FAQ
nav_order: 5
---

# Troubleshooting & FAQ

## Why am I not getting a new sign-in link when I request one?

Speechwave applies a sign-in link cooldown to requests, both by email address
and by the IP address they come from, to stop the sign-in form from being
hammered by scripts. The confirmation screen looks the same either way, so a
request made during the sign-in link cooldown looks identical to one that
actually sent an email.

- **By email**: each address can get one new link every 60 seconds.
  Requesting again sooner just doesn't send anything.
- **By IP**: the first extra request within 30 seconds is blocked. Each
  repeat violation doubles that cooldown, up to a 30-minute cap, and it
  drops back to 30 seconds as soon as a request goes through.

If you've requested a few links in quick succession, wait a minute or two,
then try once more. Sign-in links expire after 15 minutes, so if you're
troubleshooting an old one, requesting a fresh link after the sign-in
link cooldown clears is the right move.

## Why aren't emojis appearing on Google Slides?

If you just installed, updated, or reloaded the extension, refresh any Google
Slides tabs that were already open. Chrome doesn't load extension updates into
tabs you already had open, so the reaction overlay won't appear on them until
you reload the tab. Reconnecting in the popup isn't enough on its own.

## Why does the extension say "Connected" but nothing shows on my slides?

- Make sure the Google Slides tab you're presenting from was opened, or
  refreshed, after the extension was installed. See above if it wasn't.
- In full-screen presentation mode, the overlay follows you automatically. No
  extra setup needed there.

## Why am I seeing "Invalid API key" after regenerating my key?

Regenerating your key on the [Account
Settings](dashboard.html#finding-your-api-key) page immediately invalidates the
old one, so the extension needs the new key too:

1. Click **Change API key** in the extension popup.
2. Copy the new key from Account Settings using its copy button.
3. Paste it into the popup and save.
4. Click **Connect**.

You normally won't see any error while you're re-entering the key. If you do
catch a brief flash of "Invalid API key," it clears up once the new key is
saved and you click Connect.

## Why won't the extension connect?

A few different messages can show up here, each with its own fix:

- **Connecting just fails, with no specific message**: double-check the talk
  slug against the one on your [dashboard](dashboard.html); a mismatched slug is
  the most common cause.
- **"Invalid API key"**: copy your key fresh from [Account
  Settings](dashboard.html#finding-your-api-key) and re-paste it into the popup;
  it may be out of date.
- **"Too many Speechwave connections on this account"**: Speechwave allows up
  to three extension connections per account at once, across all of your talks.
  Close the extension in any browser or device you aren't using, then connect
  again. Older versions of the extension show this as **"Talk is at capacity"**,
  but it doesn't mean your audience is full. Your audience's limit is separate
  (see below).
- **"Please confirm your email before using the extension"**: confirm your
  email using the link Speechwave sent you, then reconnect.

## Why does someone in my audience see "This talk has reached its participant limit"?

On the free plan, only a limited number of people can be connected to a talk at
once. Your [dashboard](dashboard.html#plan-usage) shows your number. When a talk
is full, a new participant sees "This talk has reached its participant limit"
and a **Try again** button instead of the reaction buttons.

- The limit counts people connected right now. As soon as someone closes the
  page, their place opens up, and **Try again** reloads the page and lets the
  next person in.
- The same browser open in two tabs counts once.
- Someone whose connection drops keeps their place for 30 seconds, so a phone
  that briefly loses signal doesn't lose its spot.
- Paid plans have no participant limit. See the [pricing
  page](https://speechwave.live/pricing).

Speechwave doesn't show you this during your talk. To check afterward whether it
happened, open the session's [analytics
page](dashboard.html#when-your-audience-hit-the-participant-limit).

## Why is every reaction showing up twice on my slides?

If every reaction produces two emojis on the same Slides tab, an older version
of the extension is most likely still running on that tab alongside the current
one. This happens when the extension updates (during a new release or a Chrome
auto-update) but the Slides tab isn't refreshed afterward. Refreshing the tab
clears out the old version and resolves the duplicates.
