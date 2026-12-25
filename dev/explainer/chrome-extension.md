---
title: Chrome extension
parent: Codebase explainer
grand_parent: For developers
nav_order: 11
---

# Chrome extension

The Chrome extension is what turns a broadcast reaction into an emoji floating across a slide. It lives in its own repository, <a href="https://github.com/speechwave-live/chrome-extension">speechwave-live/chrome-extension</a>, and it's built as three cooperating pieces rather than one script.

<div class="arch-diagram">
  <div class="arch-node">
    <span class="arch-node-emoji">🎛️</span>
    <span class="arch-node-label">Popup</span>
  </div>
  <div class="arch-arrow"><span class="arch-arrow-line">→</span></div>
  <div class="arch-node highlight">
    <span class="arch-node-emoji">⚙️</span>
    <span class="arch-node-label">Background worker</span>
  </div>
  <div class="arch-arrow"><span class="arch-arrow-line">↔</span></div>
  <div class="arch-node">
    <span class="arch-node-emoji">🖥️</span>
    <span class="arch-node-label">Phoenix server</span>
  </div>
</div>
<div class="arch-diagram">
  <div class="arch-node highlight">
    <span class="arch-node-emoji">⚙️</span>
    <span class="arch-node-label">Background worker</span>
  </div>
  <div class="arch-arrow"><span class="arch-arrow-line">→</span></div>
  <div class="arch-node">
    <span class="arch-node-emoji">📄</span>
    <span class="arch-node-label">Content script</span>
  </div>
  <div class="arch-arrow"><span class="arch-arrow-line">→</span></div>
  <div class="arch-node">
    <span class="arch-node-emoji">🎉</span>
    <span class="arch-node-label">Reaction overlay on slide</span>
  </div>
</div>

<div class="two-col">
  <div class="info-card">
    <div class="info-card-label">Popup</div>
    <p><code>popup.html</code> and <code>popup.js</code>. The speaker enters a talk slug and API key here, validated client-side as long hex string. Everything the speaker does gets sent to the background worker, not straight to the content script.</p>
  </div>
  <div class="info-card">
    <div class="info-card-label">Content script</div>
    <p><code>content.js</code>, injected into Google Slides pages. Renders the reaction overlay, sized and animated per the remote config described below, and polls the current slide (see <a href="/dev/explainer/slide-tracking.html">Slide tracking</a>). It owns no socket connection of its own.</p>
  </div>
</div>

## The background service worker does the heavy lifting

<code>background/background.js</code> owns the Phoenix Socket and Channel connection for the extension's entire lifetime, not just for one open tab. It:

- Connects to <code>wss://speechwave.live/socket</code>
- Joins <code>reactions:${slug}</code> with the API key and the extension's [API version](/dev/explainer/websockets.html#api-versions)
- Relays incoming <code>new_reaction</code> events to every open Google Slides tab via <code>chrome.tabs.sendMessage</code>
- Relays <code>start_session</code>, <code>stop_session</code>, and <code>slide_changed</code> messages on behalf of the popup and content script

Because Chrome can kill and restart a Manifest V3 service worker independently of any open tab, the background worker has explicit reconnect and rejoin logic, and it guards against acting on a stale socket left over from before a restart.

## Fireworks

When enough reactions of the same emoji land in a short window, the content script triggers a fireworks burst instead of just the usual float animation.

<div class="collapsible">
  <div class="collapsible-trigger"><span class="collapsible-icon">▶</span> Why the compound trigger condition?</div>
  <div class="collapsible-body">
    <p>Fireworks fire when an emoji's in-flight count crosses a minimum threshold <em>and</em> that emoji makes up a large enough share of everything currently animating. Requiring both conditions means a single emoji spamming the screen triggers fireworks, but a big mixed burst of many different emojis doesn't, since no single emoji dominates it.</p>
    <p>A global fireworks cooldown keeps it to one burst at a time, and in-flight counts are tracked by incrementing on spawn and decrementing when the animation ends, so the count naturally settles as animations finish. The trigger logic is extracted into a pure function in <code>lib/fireworks.js</code>, dual-exported for both Jest and the browser, the same pattern used by the extension's adapter modules.</p>
    <p>The burst itself renders sixteen particles using the Web Animations API rather than CSS keyframes, because each particle needs its own computed target position, something plain CSS keyframes can't parameterize per element. A safety timeout resets the "fireworks active" flag a couple of seconds later, in case an animation-end event doesn't fire, for example if the reaction overlay gets re-parented mid-transition.</p>
  </div>
</div>

The speaker turns fireworks on or off from the account Settings page on speechwave.live, not from the popup. See the next section for how that setting, and the reaction overlay size, actually gets to the extension.

## Remote config: reaction overlay size and fireworks

A speaker's extension settings, the reaction overlay size and whether fireworks play, live on the account Settings page instead of anywhere in the extension. The backend also ships extension tuning alongside them. These are Speechwave-wide animation values, such as font size ratios and fireworks spread distance, that used to be hardcoded in <code>content.js</code>. Bundling all of it into the channel join reply means the team can retune how the reaction overlay looks with a backend deploy. No new Chrome Web Store submission needed.

<div class="collapsible">
  <div class="collapsible-trigger"><span class="collapsible-icon">▶</span> How the config actually reaches a slide</div>
  <div class="collapsible-body">
    <p>The reactions channel's join reply carries a <code>{settings, tuning}</code> payload built by <code>join_payload/1</code> (see <a href="/dev/explainer/websockets.html">WebSockets</a>), sourced from the speaker's saved settings and <a href="https://github.com/speechwave-live/speechwave/blob/main/lib/speechwave/extension_tuning.ex"><code>Speechwave.ExtensionTuning.current/0</code></a>. <code>background.js</code> caches that payload in memory and in <code>chrome.storage.local</code>, so it survives a Manifest V3 service worker restart, then broadcasts it to every open Slides tab as a <code>SET_REMOTE_CONFIG</code> message. A tab that's already open when the join happens, or reloads mid-session, asks for it directly with a <code>GET_REMOTE_CONFIG</code> request instead of waiting on the next broadcast.</p>
    <p>If a payload is ever missing a value, an old backend that hasn't deployed this yet, or a hand-edited tuning map mid-change, the content script fills in just that key from a shared set of defaults rather than failing outright. Both the background worker and the content script fall back to the same hardcoded defaults, kept in one file, <code>lib/default_remote_config.js</code>, so the extension still renders something sensible before its first successful join.</p>
  </div>
</div>

<code>content.js</code> sizes the reaction overlay as a percentage of the slide's actual rendered dimensions, <code>slideDimension * (reaction_overlay_size_percent / 100)</code>, rather than a fixed pixel box. Emoji font size, rise distance, and fireworks spread all scale off that same box using the extension tuning ratios, so a wider slide gets a proportionally wider reaction overlay instead of the same absolute size crammed into more or less room.

## Fullscreen re-parenting

The reaction overlay is a <code>position: fixed</code> element attached to <code>&lt;body&gt;</code>, and Google Slides fullscreen mode creates a new stacking context that hides it. The extension handles this by re-parenting the reaction overlay into the fullscreen element on <code>fullscreenchange</code>, and moving it back to <code>&lt;body&gt;</code> on exit.

## Where the code lives

All of this lives in the separate chrome-extension repository:

<ul>
  <li><a href="https://github.com/speechwave-live/chrome-extension/blob/main/background/background.js">background/background.js</a></li>
  <li><a href="https://github.com/speechwave-live/chrome-extension/blob/main/adapters/google_slides.js">adapters/google_slides.js</a></li>
  <li><a href="https://github.com/speechwave-live/chrome-extension/blob/main/adapters/index.js">adapters/index.js</a></li>
  <li><a href="https://github.com/speechwave-live/chrome-extension/blob/main/lib/fireworks.js">lib/fireworks.js</a></li>
  <li><a href="https://github.com/speechwave-live/chrome-extension/blob/main/lib/default_remote_config.js">lib/default_remote_config.js</a></li>
  <li><a href="https://github.com/speechwave-live/chrome-extension/blob/main/lib/phoenix.js">lib/phoenix.js</a></li>
  <li><a href="https://github.com/speechwave-live/chrome-extension/blob/main/content/content.js">content/content.js</a></li>
  <li><a href="https://github.com/speechwave-live/chrome-extension/blob/main/popup/popup.js">popup/popup.js</a></li>
  <li><a href="https://github.com/speechwave-live/chrome-extension/blob/main/manifest.json">manifest.json</a></li>
</ul>
