---
layout: default
lang: en_US
title: JeeGovee Changelog
pluginId: jeegovee
icon: /plugins/jeegovee/images/jeegovee_icon.png
permalink: /plugins/jeegovee/en_US/changelog/
---

<h1>JeeGovee Changelog</h1>

<h2>Version 1.3.1 <span class="tag beta">BETA</span> (19/12/2026)</h2>
<ul>
  <li><strong>Network resilience</strong> — transient Govee cloud API failures (HTTP 502, SSL timeout) are now logged as warnings instead of errors: a short server-side outage is no longer mistaken for a plugin issue.</li>
  <li><strong>Smoother online status</strong> — a single network failure no longer marks the device offline: 2 consecutive failures are required (counter resets on first success), avoiding false offline alerts at night.</li>

  <li><strong>Per-model equipment icon</strong> — each device automatically gets the official icon of its Govee model (lamp, strip, plug…) as its Jeedom equipment image, with a generic icon for uncovered models. Applied during sync.</li>
</ul>

<h2>Version 1.3 <span class="tag beta">BETA</span> (17/12/2026)</h2>
<ul>
  <li><strong>Dedicated mobile template</strong> — on mobile, every device shows a compact finger-friendly tile: status, large switch, brightness slider and color dot (without the Effect pop-up, unusable with a finger).</li>
  <li><strong>Visible API errors</strong> — rejected API key (401/403) or Govee quota reached (429): a clear message appears in the Jeedom message center (bell icon), without spam (1 message per hour maximum).</li>
</ul>

<h2>Version 1.2 <span class="tag beta">BETA</span> (17/12/2026)</h2>
<ul>
  <li><strong>LAN mode driven from the interface</strong> — "Local IP (LAN)" field on each device page: when LAN mode is enabled in the plugin configuration, commands (On/Off, Brightness, Color, Color temperature) go directly over the local network using the official Govee protocol (UDP, no cloud, no quota, instant response), with a transparent cloud fallback on failure.</li>
  <li><strong>LAN mode: automatic discovery</strong> — on Synchronize, a local network scan (official Govee protocol, UDP multicast) finds each device's IP and fills the "Local IP (LAN)" field by itself, no input required.</li>
  <li><strong>Device names</strong> — the sync uses the name set in Govee Home ("Ruban Led Bureau"...), never overwriting a custom name on the Jeedom side.</li>
  <li><strong>Effects: easier completion</strong> — a scene name missing from the translation table is reported in the plugin log (once per label), making it easy to add.</li>
</ul>

<h2>Version 1.1 <span class="tag beta">BETA</span> (16/12/2026)</h2>
<ul>
  <li><strong>Device template</strong> (<code>toHtml()</code> + <code>getTemplate()</code> mechanism, like the aTVremote plugin): <code>core/template/dashboard/jeegovee.html</code> + <strong>v4 dashboard tile, "Fred_Hue style"</strong> (frosted glass, dimmed rotating blue neon when off, SVG bulb with <em>On / Off</em> status, online button, color dot, Effect as chip pop-up), CSS in a <strong>separate folder</strong> <code>core/template/dashboard/css/jeegovee.css</code> loaded with <code>?v=#cssVersion#</code> (cache busting, aTVremote mechanism) — the dashboard rendering becomes native to the plugin, no DOM scanning.</li>
  <li><strong>Tile: dimensions driven by Jeedom</strong> — the width follows the device setting (core <code>#width#</code> tag, 230 px by default, resizable with the mouse in dashboard edit mode) and the height adapts automatically to the number of displayed rows (a missing Effect no longer leaves a gap).</li>
  <li><strong>Tile: exact Fred_Hue visual alignment</strong> — 46×24 slide switch (18 px knob, rounded corners preserved against core CSS, no check mark), brightness and color temperature rows with ☀ / 🌡 icon labels and % / K suffixed values, row compaction and positioning taken from the Fred_Hue widget.</li>
  <li><strong>Effects translated</strong> — scene names returned by the Govee API (Sunset, Movie, Starry Sky...) are translated in the Effect select (device page) and on the tile; falls back to the original label if unknown, Govee values unchanged.</li>
  <li><strong>Scenes: deduplication on sync</strong> — the Govee API returns the full catalog with duplicates (Sunset, Rainbow, Christmas... twice): only the first occurrence of each scene is kept in the Effect select.</li>
  <li><strong>Critical fix</strong>: the <code>type</code>/<code>instance</code> configurations of action commands (Color, Effect, Brightness, Color temperature, Toggle) are now set on every sync — without them, the API call went out with empty fields (HTTP 400 "Field validation failed"). Existing commands are repaired on the next Synchronize.</li>
  <li><strong>Fix</strong>: the tile sends <code>value</code> to <code>jeedom.cmd.execute</code> (format expected by Jeedom 4.6), not <code>options</code>.</li>
  <li><strong>Fix</strong>: render cache purge (<code>emptyCacheWidget</code>) on every sync so the dashboard no longer runs old command IDs.</li>
  <li><strong>Fix</strong>: autoloader compatibility — all plugin class invocations are lowercase (<code>jeegovee::</code>, <code>jeegoveeCmd::</code>, <code>jeegoveeLan::</code>) and the LAN file is renamed <code>jeegoveeLan.class.php</code> (the autoloader builds the path from the invocation casing).</li>
  <li><strong>Fix</strong>: the template root div is now the first node of the rendered HTML (Jeedom 4.6 core reads <code>data-eqLogic_uid</code> on <code>childNodes[0]</code>; a stray leading node froze the refresh of every widget on the page).</li>
  <li><strong>Fix</strong>: restored the <code>&lt;?php</code> tag at the top of the class/LAN/ajax files (losing it polluted all the plugin's ajax responses and froze the dashboard).</li>
  <li><strong>Robustness</strong>: <code>toHtml()</code> is protected (try/catch) — an exception on one device no longer interrupts the rendering of the following tiles; a small error tile and logging instead.</li>
  <li><strong>Safety guard</strong>: the Effect select executed without a value (unreloaded page) shows a clear message instead of sending an invalid value to Govee.</li>
</ul>

<h2>Version 1.0 <span class="tag beta">BETA</span> <span class="tag stable">STABLE</span> (15/12/2026)</h2>
<p>First released version. The <code>beta</code> and <code>main</code> (stable) branches are identical as of this date.</p>
<ul>
  <li>Initial version: control through the Govee v2 cloud API.</li>
  <li>Automatic synchronization of the Govee account devices (one equipment per device).</li>
  <li>Commands: On/Off/Toggle, Brightness (1-100), Color (#RRGGBB), Color temperature (Kelvin, compatible devices), Effect (dynamic scenes).</li>
  <li>State refresh every 5 minutes: State, Online, Brightness, Color, Color temperature.</li>
  <li>Immediate state update after each command (optimistic update).</li>
  <li>Dynamic scenes fetched through the dedicated Govee endpoint (Effect select, 40+ scenes depending on the device).</li>
  <li>Govee specifics handled: minimum brightness 1, color as RGB integer, scenes with object identifiers (paramId/id), automatic removal of inapplicable commands (color temperature on RGB string lights, segmented capabilities, music mode).</li>
  <li>Market documentation (fr_FR / en_US) and changelog hosted on GitHub Pages, <code>#language#</code> links in info.json.</li>
</ul>
