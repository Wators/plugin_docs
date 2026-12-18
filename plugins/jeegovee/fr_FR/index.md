---
layout: default
lang: fr_FR
title: JeeGovee
pluginId: jeegovee
icon: /plugins/jeegovee/images/jeegovee_icon.png
---

<h1>Plugin JeeGovee</h1>
<p>Plugin Jeedom pour contrôler vos appareils <strong>Govee</strong> (guirlandes et rubans LED, humidificateurs, prises connectées...) via l'<strong>API officielle Govee Developer API v2</strong> (cloud).</p>

<h2>Présentation</h2>
<p>Après saisie de votre clé API Govee, le plugin synchronise automatiquement tous les appareils de votre compte et crée pour chacun un équipement Jeedom avec ses commandes réellement supportées :</p>
<ul>
  <li><strong>Etat</strong> (info binaire) : appareil allumé/éteint — utilisable avec les widgets de type lumière (univers <code>light</code>),</li>
  <li><strong>On / Off / Basculer</strong> (actions) : contrôle de l'alimentation,</li>
  <li><strong>Luminosité</strong> (slider 1-100) avec retour d'état,</li>
  <li><strong>Couleur</strong> (colorpicker #RRGGBB) avec retour d'état,</li>
  <li><strong>Couleur temp</strong> (Kelvin) sur les appareils équipés de LED blanches,</li>
  <li><strong>Effet</strong> (select) : les scènes dynamiques Govee (Aurora, Sunset, Christmas... plus de 40 selon l'appareil),</li>
  <li><strong>En ligne</strong> (info binaire) : l'appareil est joignable via l'API.</li>
</ul>
<p>Les états sont rafraîchis automatiquement toutes les 5 minutes (cron), et mis à jour immédiatement après chaque commande passée depuis Jeedom.</p>

<h2>Installation</h2>
<ol>
  <li>Installez le plugin depuis le Market Jeedom (ou copiez le dépôt GitHub dans <code>plugins/jeegovee</code>),</li>
  <li>Activez le plugin,</li>
  <li>Récupérez une clé API sur le site <a href="https://developer.govee.com">Govee Developer</a> (compte Govee requis),</li>
  <li>Collez la clé dans la page de configuration du plugin et enregistrez.</li>
</ol>

<h2>Configuration</h2>
<h3>Clé API</h3>
<p>Sur <a href="https://developer.govee.com">developer.govee.com</a> : créez un compte (avec l'adresse e-mail de votre compte Govee Home), puis « Create API Key ». Copiez la clé (36 caractères) dans la configuration du plugin.</p>
<div class="info">L'appel de test « Vérifier la clé » interroge l'API et affiche le nombre d'appareils détectés sur votre compte.</div>

<h3>Synchronisation</h3>
<p>Le bouton <strong>Synchroniser</strong> (page de configuration ou onglet équipement) :</p>
<ul>
  <li>récupère tous les appareils du compte Govee et crée un équipement par appareil,</li>
  <li>récupère la liste des scènes dynamiques de chaque appareil (select <strong>Effet</strong>),</li>
  <li>met à jour les libellés et bornes des commandes existantes (elle est sans risque à refaire),</li>
  <li>nettoie les commandes devenues inapplicables (ex. température de couleur sur les guirlandes RGB sans LED blanche),</li>
  <li>purge le cache de rendu des tuiles pour que le dashboard utilise immédiatement les commandes à jour ;</li>
  <li>si le mode LAN est activé, scanne le réseau local et renseigne l'IP de chaque appareil automatiquement.</li>
</ul>
<div class="warn">La clé API est stockée dans la configuration du plugin : ne partagez pas une sauvegarde de votre Jeedom publiquement.</div>

<h2>Commandes par appareil</h2>
<table>
  <tr><th>Commande</th><th>Type</th><th>Description</th></tr>
  <tr><td>Etat</td><td>info (binaire)</td><td>1 = allumé, 0 = éteint (univers light, compatible widgets)</td></tr>
  <tr><td>En ligne</td><td>info (binaire)</td><td>1 = joignable via l'API Govee</td></tr>
  <tr><td>On / Off</td><td>action</td><td>Allumer / éteindre</td></tr>
  <tr><td>Basculer</td><td>action</td><td>Toggle</td></tr>
  <tr><td>Luminosité</td><td>action (slider 1-100) + info</td><td>Pourcentage, refusé par Govee en dessous de 1</td></tr>
  <tr><td>Couleur</td><td>action (couleur #RRGGBB) + info</td><td>Convertie en entier RGB pour l'API v2</td></tr>
  <tr><td>Couleur temp</td><td>action (slider Kelvin) + info</td><td>Uniquement sur les appareils avec LED blanches</td></tr>
  <tr><td>Effet</td><td>action (select)</td><td>Scènes dynamiques Govee de l'appareil</td></tr>
</table>

<h2>Tuile dashboard</h2>
<p>Depuis la v1.1, chaque appareil dispose d'une <strong>tuile native</strong> sur le dashboard (mécanisme de template d'équipement, sans dépendance externe) :</p>
<ul>
  <li>statut <strong>Allumé / Éteint</strong> avec ampoule, interrupteur, curseurs de luminosité et de température de couleur (valeurs en % / K), pastille couleur et select <strong>Effet</strong> : tout est pilotable directement depuis la tuile,</li>
  <li>les noms de scènes sont <strong>traduits en français</strong> (Coucher de soleil, Ciel étoilé...), avec repli sur le libellé Govee d'origine,</li>
  <li>la <strong>largeur</strong> suit le réglage de l'équipement : en mode édition du dashboard, tirez le bord de la tuile à la souris pour la redimensionner,</li>
  <li>la <strong>hauteur</strong> s'adapte automatiquement au nombre de commandes de l'appareil,</li>
  <li>sur mobile, le même template est utilisé (rendu compact).</li>
</ul>
<div class="info">Après une mise à jour du plugin, un <strong>Ctrl+Shift+R</strong> (vidage du cache navigateur) suffit à récupérer la dernière version du style de tuile.</div>

<h2>Retour d'état</h2>
<p>Un cron (toutes les 5 minutes par défaut) interroge l'état de chaque appareil et met à jour les commandes info (Etat, En ligne, Luminosité, Couleur, Couleur temp). Après chaque commande envoyée depuis Jeedom, la commande info correspondante est mise à jour immédiatement (mise à jour optimiste), le cron rattrapant ensuite l'état réel (si l'appareil a été modifié depuis l'application Govee, par exemple).</p>

<h2>Problèmes connus / FAQ</h2>
<ul>
  <li><strong>Ma guirlande n'a pas de commande Couleur temp</strong> : elle n'a pas de LED blanche, Govee refuse toute valeur. Normal.</li>
  <li><strong>Le select Effet est vide</strong> : relancez Synchroniser (la liste des scènes est récupérée à ce moment-là).</li>
  <li><strong>Erreur 401/403</strong> : clé API invalide ou non encore active (la première activation côté Govee peut prendre quelques minutes).</li>
  <li><strong>Erreur 429</strong> : quota d'appels de l'API Govee atteint, patientez.</li>
  <li><strong>Les commandes segmented* / musicMode n'existent pas</strong> : capacités complexes (contrôle par segment, mode musique) volontairement non exposées.</li>
</ul>

<h2>Changelog</h2>
<p>Voir la page <a href="{{ site.baseurl }}/plugins/jeegovee/fr_FR/changelog/">changelog</a>.</p>
