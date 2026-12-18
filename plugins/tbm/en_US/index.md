---
layout: default
lang: en_US
title: TBM
pluginId: tbm
icon: /plugins/tbm/images/tbm_icon.png
---

<h1>TBM Plugin</h1>
<p>Real-time info for TBM transit lines (tram, bus, river shuttle) of Bordeaux Métropole</p>

<section>
<h2>Overview</h2>
<p>The TBM plugin uses the Bordeaux Métropole open data SIRI-Lite API to provide in Jeedom:</p>
<ul>
<li><b>Stops</b>: real-time next departures at a stop (per line and direction), via the <code>stop-monitoring</code> feed;</li>
<li><b>Traffic</b>: network alerts (disruptions, relocated stops...), via the <code>general-message</code> feed.</li>
</ul>
<p class="info">No account required: the plugin uses the public open data key. A dedicated key can be set in the plugin configuration.</p>
</section>

<section>
<h2>Configuration</h2>
<p><b>Plugins → Transport → TBM → Configuration</b>:</p>
<ul>
<li><b>API key (AccountKey)</b>: leave empty to use the default public open data key;</li>
<li><b>Departures per direction</b>: number of departures stored per line and direction (1 to 5, default 2).</li>
</ul>
<p>When the plugin is enabled, a refresh cron (every minute) is created automatically.</p>
</section>

<section>
<h2>Add a stop</h2>
<ol>
<li><b>Plugins → Transport → TBM</b>;</li>
<li>Type at least 3 characters of the stop name (e.g. "Porte de Bourgogne");</li>
<li>Select the stop then click <b>Create equipment</b>: commands are created immediately.</li>
</ol>
<p>For each line + direction serving the stop:</p>
<table>
<tr><th>Command</th><th>Type</th><th>Description</th></tr>
<tr><td><code>line &gt; destination : next</code></td><td>numeric (min)</td><td>waiting time in minutes</td></tr>
<tr><td><code>line &gt; destination : expected time</code></td><td>HH:MM</td><td>next departure time</td></tr>
<tr><td><code>line &gt; destination : departure n°X</code></td><td>numeric</td><td>for X = 2..N</td></tr>
<tr><td><code>Last update</code></td><td>datetime</td><td>refresh timestamp</td></tr>
</table>
<p>Scenario example: <code>IF [Appartement][Porte de Bourgogne][A &gt; Floirac : prochain] &lt; 5 THEN ...</code></p>
</section>

<section>
<h2>Add traffic alerts</h2>
<p>Click <b>Add traffic equipment</b>: creates <code>Number of alerts</code>, <code>Traffic alerts</code> commands and one command per affected line.</p>
</section>

<section>
<h2>Troubleshooting</h2>
<ul>
<li>Test the API: <code>https://bdx.mecatran.com/utw/ws/siri/2.0/bordeaux/check-status.json?AccountKey=opendata-bordeaux-metropole-flux-gtfs-rt</code></li>
<li>Logs: plugin TBM error level (Administration → Logs);</li>
<li>Stop cache (24 h): <code>stoppoints.json</code> in the Jeedom temp folder;</li>
<li>The <code>tbm::pull</code> cron must be active in Administration → Task engine.</li>
</ul>
</section>

<section>
<h2>Report an issue</h2>
<p>Found a bug or have an idea? <a href="https://github.com/Wators/plugin-tbm/issues">Open a ticket on GitHub</a>.</p>
</section>

<section>
<h2>License</h2>
<p>AGPL-3.0 © Frédéric Pottier</p>
</section>
