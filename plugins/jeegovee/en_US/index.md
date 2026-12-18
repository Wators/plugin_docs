---
layout: default
lang: en_US
title: JeeGovee
pluginId: jeegovee
icon: /plugins/jeegovee/images/jeegovee_icon.png
---

<h1>JeeGovee plugin</h1>
<p>Jeedom plugin to control your <strong>Govee</strong> devices (LED string/strip lights, humidifiers, smart plugs...) through the official <strong>Govee Developer API v2</strong> (cloud).</p>

<h2>Overview</h2>
<p>After entering your Govee API key, the plugin automatically syncs every device of your account and creates one Jeedom equipment per device, with only the commands actually supported:</p>
<ul>
  <li><strong>Etat</strong> (binary info): on/off state — light universe, works with light widgets,</li>
  <li><strong>On / Off / Basculer</strong> (actions): power control,</li>
  <li><strong>Luminosité</strong> (slider 1-100) with state feedback,</li>
  <li><strong>Couleur</strong> (#RRGGBB color picker) with state feedback,</li>
  <li><strong>Couleur temp</strong> (Kelvin) on devices with white LEDs,</li>
  <li><strong>Effet</strong> (select): Govee dynamic scenes (Aurora, Sunset, Christmas... 40+ depending on the device),</li>
  <li><strong>En ligne</strong> (binary info): device reachable through the API.</li>
</ul>
<p>States refresh automatically every 5 minutes (cron) and update immediately after each command sent from Jeedom.</p>

<h2>Installation</h2>
<ol>
  <li>Install the plugin from the Jeedom Market (or copy the GitHub repository into <code>plugins/jeegovee</code>),</li>
  <li>Enable the plugin,</li>
  <li>Get an API key from the <a href="https://developer.govee.com">Govee Developer</a> website (Govee account required),</li>
  <li>Paste the key in the plugin configuration page and save.</li>
</ol>

<h2>Configuration</h2>
<h3>API key</h3>
<p>On <a href="https://developer.govee.com">developer.govee.com</a>: create an account (with the e-mail of your Govee Home account), then "Create API Key". Paste the 36-character key in the plugin configuration.</p>
<div class="info">The "check key" test call queries the API and reports how many devices were found on your account.</div>

<h3>Synchronization</h3>
<p>The <strong>Synchroniser</strong> button fetches all devices from the Govee account, creates one equipment per device, retrieves each device's dynamic scene list (the <strong>Effet</strong> select), refreshes command labels and bounds, removes commands that are not applicable (e.g. color temperature on RGB-only string lights), purges the tile render cache so the dashboard immediately uses up-to-date commands, and (if LAN mode is enabled) scans the local network to fill in each device IP automatically. Safe to run again at any time.</p>

<h2>Dashboard tile</h2>
<p>Since v1.1, each device has a <strong>native dashboard tile</strong> (equipment template mechanism, no external dependency):</p>
<ul>
  <li><strong>On / Off</strong> status with bulb icon, toggle switch, brightness and color temperature sliders (values in % / K), color swatch and <strong>Effet</strong> (scene) select: everything is controllable right from the tile,</li>
  <li>scene names are <strong>translated to French</strong> (with fallback to the original Govee label),</li>
  <li>the <strong>width</strong> follows the equipment setting: in dashboard edit mode, drag the tile border with the mouse to resize it,</li>
  <li>the <strong>height</strong> automatically adapts to the number of commands of the device,</li>
  <li>on mobile, the same template is used (compact rendering).</li>
</ul>
<div class="info">After a plugin update, a <strong>Ctrl+Shift+R</strong> (browser cache refresh) is enough to get the latest tile style.</div>

<h2>State feedback</h2>
<p>A cron (every 5 minutes by default) queries each device state and updates the info commands (Etat, En ligne, Luminosité, Couleur). After every command sent from Jeedom, the matching info command updates immediately (optimistic update); the cron then catches up with the real state.</p>

<h2>Known issues / FAQ</h2>
<ul>
  <li><strong>No "Couleur temp" command on my string lights</strong>: they have no white LED, Govee rejects any value. Expected.</li>
  <li><strong>The Effet select is empty</strong>: run Synchroniser again (scene lists are fetched at sync time).</li>
  <li><strong>401/403 error</strong>: invalid or not-yet-active API key (first activation on Govee's side can take a few minutes).</li>
  <li><strong>429 error</strong>: Govee API quota reached, please wait.</li>
</ul>

<h2>Changelog</h2>
<p>See the <a href="{{ site.baseurl }}/plugins/jeegovee/en_US/changelog/">changelog</a> page (French).</p>
