---
layout: default
lang: fr_FR
title: TBM
pluginId: tbm
icon: /plugins/tbm/images/tbm_icon.png
---

<h1>Plugin TBM</h1>
<p>Récupération des infos des lignes TBM (tram, bus, Batcub) de Bordeaux Métropole</p>

<section>
<h2>Présentation</h2>
<p>Le plugin TBM exploite l'API SIRI-Lite de l'<b>open data Bordeaux Métropole</b> pour fournir dans Jeedom :</p>
<ul>
<li><b>Arrêts</b> : prochains passages en temps réel à un point d'arrêt (par ligne et direction), via le flux <code>stop-monitoring</code> ;</li>
<li><b>Trafic</b> : alertes du réseau (perturbations, arrêts déplacés...), via le flux <code>general-message</code>.</li>
</ul>
<p class="info">Aucun compte requis : le plugin utilise la clé publique open data. Une clé dédiée peut être renseignée en configuration.</p>
</section>

<section>
<h2>Configuration</h2>
<p><b>Plugins → Transport → TBM → Configuration</b> :</p>
<ul>
<li><b>Clé API (AccountKey)</b> : laisser vide pour utiliser la clé publique open data (défaut) ;</li>
<li><b>Passages par direction</b> : nombre de passages mémorisés par ligne et direction (1 à 5, défaut 2).</li>
</ul>
<p>À l'activation du plugin, un cron de rafraîchissement (chaque minute) est créé automatiquement.</p>
</section>

<section>
<h2>Ajouter un arrêt</h2>
<ol>
<li><b>Plugins → Transport → TBM</b> ;</li>
<li>Taper au moins 3 caractères du nom de l'arrêt (ex : « Porte de Bourgogne ») ;</li>
<li>Sélectionner l'arrêt puis <b>Créer l'équipement</b> : les commandes sont créées immédiatement.</li>
</ol>
<p>Pour chaque ligne + direction desservant l'arrêt :</p>
<table>
<tr><th>Commande</th><th>Type</th><th>Description</th></tr>
<tr><td><code>ligne &gt; destination : prochain</code></td><td>numérique (min)</td><td>attente en minutes</td></tr>
<tr><td><code>ligne &gt; destination : heure prévue</code></td><td>HH:MM</td><td>heure du prochain passage</td></tr>
<tr><td><code>ligne &gt; destination : passage n°X</code></td><td>numérique</td><td>pour X = 2..N</td></tr>
<tr><td><code>Dernière mise à jour</code></td><td>date/heure</td><td>horodatage du refresh</td></tr>
</table>
<p>Exemple de scénario : <code>SI [Appartement][Porte de Bourgogne][A &gt; Floirac : prochain] &lt; 5 ALORS ...</code></p>
</section>

<section>
<h2>Ajouter le trafic</h2>
<p>Bouton <b>Ajouter un équipement trafic</b> : commandes <code>Nombre d'alertes</code>, <code>Alertes trafic</code> et une commande par ligne concernée.</p>
</section>

<section>
<h2>Dépannage</h2>
<ul>
<li>Tester l'API : <code>https://bdx.mecatran.com/utw/ws/siri/2.0/bordeaux/check-status.json?AccountKey=opendata-bordeaux-metropole-flux-gtfs-rt</code></li>
<li>Logs : niveau error du plugin TBM (Administration → Logs) ;</li>
<li>Cache des arrêts (24 h) : fichier <code>stoppoints.json</code> dans le dossier temporaire Jeedom ;</li>
<li>Le cron <code>tbm::pull</code> doit être actif dans Administration → Moteur de tâches.</li>
</ul>
</section>

<section>
<h2>Signaler un problème</h2>
<p>Un bug ou une idée d'amélioration ? <a href="https://github.com/Wators/plugin-tbm/issues">Ouvrez un ticket sur GitHub</a>.</p>
</section>

<section>
<h2>Licence</h2>
<p>AGPL-3.0 © Frédéric Pottier</p>
</section>
