---
layout: default
lang: fr_FR
title: Changelog JeeGovee
pluginId: jeegovee
icon: /plugins/jeegovee/images/jeegovee_icon.png
permalink: /plugins/jeegovee/fr_FR/changelog/
---

<h1>Changelog JeeGovee</h1>

<h2>Version 1.3.1 <span class="tag beta">BETA</span> (19/12/2026)</h2>
<ul>
  <li><strong>Robustesse réseau</strong> — les micro-indisponibilités de l'API cloud Govee (HTTP 502, timeout SSL) sont désormais journalisées en avertissement et non en erreur : une coupure passagère du serveur Govee n'est plus confondue avec un défaut du plugin.</li>
  <li><strong>Statut « En ligne » lissé</strong> — un unique échec réseau ne bascule plus l'équipement en hors ligne : il faut 2 échecs consécutifs (compteur remis à zéro au premier succès), pour éviter les faux « hors ligne » nocturnes.</li>

  <li><strong>Icône d'équipement selon le modèle</strong> — chaque appareil reçoit automatiquement l'icône officielle de son modèle Govee (lampe, ruban, prise…) comme image d'équipement Jeedom, avec une icône générique pour les modèles non couverts. Appliqué à la synchronisation, sans écraser les images personnalisées des autres modèles.</li>
</ul>

<h2>Version 1.3 <span class="tag beta">BETA</span> (17/12/2026)</h2>
<ul>
  <li><strong>Template mobile dédié</strong> — sur mobile, chaque appareil affiche une tuile compacte pensée pour le doigt : statut, gros interrupteur, curseur de luminosité et pastille couleur (sans pop-up Effet, illisible au doigt).</li>
  <li><strong>Erreurs API visibles</strong> — clé API refusée (401/403) ou quota Govee atteint (429) : un message clair apparaît dans le centre de messages de Jeedom (cloche), sans spam (1 message par heure maximum).</li>
</ul>

<h2>Version 1.2 <span class="tag beta">BETA</span> (17/12/2026)</h2>
<ul>
  <li><strong>Mode LAN pilotable depuis l'interface</strong> — champ « IP locale (LAN) » sur la page de chaque équipement : quand le mode LAN est activé dans la configuration du plugin, les commandes (On/Off, Luminosité, Couleur, Couleur temp) passent en direct sur le réseau local selon le protocole officiel Govee (UDP, sans cloud ni quota, réponse immédiate), avec repli transparent sur le cloud en cas d'échec.</li>
  <li><strong>Mode LAN : découverte automatique</strong> — au Synchroniser, un scan du réseau local (protocole officiel Govee, multicast UDP) retrouve l'IP de chaque appareil et remplit le champ « IP locale (LAN) » tout seul, sans aucune saisie.</li>
  <li><strong>Noms d'équipements</strong> — la synchro reprend le nom donné dans Govee Home (« Ruban Led Bureau »...), sans jamais écraser un nom personnalisé côté Jeedom.</li>
  <li><strong>Effets : complétion facilitée</strong> — un nom de scène absent de la table de traduction est signalé dans le log du plugin (une fois par libellé), pour l'ajouter facilement.</li>
</ul>

<h2>Version 1.1 <span class="tag beta">BETA</span> (16/12/2026)</h2>
<ul>
  <li><strong>Template d'équipement</strong> (mécanisme <code>toHtml()</code> + <code>getTemplate()</code>, comme le plugin aTVremote) : <code>core/template/dashboard/jeegovee.html</code> + <strong>tuile dashboard v4 « style Fred_Hue »</strong> (verre dépoli, néon bleu rotatif atténué éteint, ampoule SVG avec statut <em>Allumé / Éteint</em>, bouton En ligne, pastille couleur, Effet en pop-up de puces), CSS dans un <strong>dossier séparé</strong> <code>core/template/dashboard/css/jeegovee.css</code> chargé avec <code>?v=#cssVersion#</code> (anti-cache, mécanisme aTVremote) — le rendu du dashboard devient natif au plugin, sans scan DOM.</li>
  <li><strong>Tuile : dimensions pilotées par Jeedom</strong> — la largeur suit le réglage de l'équipement (tag <code>#width#</code> du cœur, 230 px par défaut, redimensionnable à la souris en mode édition du dashboard) et la hauteur s'adapte automatiquement au nombre de lignes affichées (l'Effet absent ne laisse plus de vide).</li>
  <li><strong>Tuile : alignement visuel exact Fred_Hue</strong> — interrupteur slide 46×24 (bouton 18 px, arrondis préservés face au CSS du cœur, sans coche de validation), lignes luminosité et température de couleur avec libellés-icônes ☀ / 🌡 et valeurs suffixées % / K, compactage des lignes et positionnement repris du widget Fred_Hue.</li>
  <li><strong>Effets en français</strong> — les noms de scènes renvoyés par l'API Govee (Sunset, Movie, Starry Sky...) sont traduits dans le select Effet (page équipement) et sur la tuile ; repli sur le libellé d'origine si inconnu, valeurs Govee inchangées.</li>
  <li><strong>Scènes : dédoublonnage à la synchro</strong> — l’API Govee renvoie le catalogue complet avec des doublons (Sunset, Rainbow, Christmas... en double) : seule la première occurrence de chaque scène est conservée dans le select Effet.</li>
  <li><strong>Correction critique</strong> : les configurations <code>type</code>/<code>instance</code> des commandes action (Couleur, Effet, Luminosité, Couleur temp, Basculer) sont désormais posées à chaque synchro — sans elles, l'appel API partait avec des champs vides (HTTP 400 « Field validation failed »). Les commandes existantes sont réparées au prochain Synchroniser.</li>
  <li><strong>Correction</strong> : la tuile envoie <code>value</code> à <code>jeedom.cmd.execute</code> (format attendu par Jeedom 4.6), pas <code>options</code>.</li>
  <li><strong>Correction</strong> : purge du cache de rendu (<code>emptyCacheWidget</code>) à chaque synchro pour que le dashboard n'exécute plus d'anciens IDs de commandes.</li>
  <li><strong>Correction</strong> : compatibilité autoloader — toutes les invocations de classes du plugin sont en minuscules (<code>jeegovee::</code>, <code>jeegoveeCmd::</code>, <code>jeegoveeLan::</code>) et le fichier LAN est renommé <code>jeegoveeLan.class.php</code> (l'autoloader construit le chemin depuis la casse d'invocation).</li>
  <li><strong>Correction</strong> : la div racine du template est bien le premier nœud du HTML rendu (le cœur Jeedom 4.6 lit <code>data-eqLogic_uid</code> sur <code>childNodes[0]</code> ; un nœud de tête parasite gelait le rafraîchissement de tous les widgets de la page).</li>
  <li><strong>Correction</strong> : restauration de la balise <code>&lt;?php</code> en tête des fichiers classe/LAN/ajax (sa perte polluait toutes les réponses ajax du plugin et figeait le dashboard).</li>
  <li><strong>Robustesse</strong> : <code>toHtml()</code> est blindé (try/catch) — une exception sur un appareil n'interrompt plus le rendu des tuiles suivantes ; mini-tuile d'erreur et journalisation à la place.</li>
  <li><strong>Garde-fou</strong> : le select Effet exécuté sans valeur (page non rechargée) affiche un message clair au lieu d'envoyer une valeur invalide à Govee.</li>
</ul>

<h2>Version 1.0 <span class="tag beta">BETA</span> <span class="tag stable">STABLE</span> (15/12/2026)</h2>
<p>Première version publiée. Les branches <code>beta</code> et <code>main</code> (stable) sont identiques à cette date.</p>
<ul>
  <li>Version initiale : contrôle via l'API cloud Govee v2.</li>
  <li>Synchronisation automatique des appareils du compte Govee (un équipement par appareil).</li>
  <li>Commandes : On/Off/Basculer, Luminosité (1-100), Couleur (#RRGGBB), Couleur temp (Kelvin, appareils compatibles), Effet (scènes dynamiques).</li>
  <li>Retour d'état toutes les 5 minutes : Etat, En ligne, Luminosité, Couleur, Couleur temp.</li>
  <li>Mise à jour immédiate de l'état après chaque commande (mise à jour optimiste).</li>
  <li>Scènes dynamiques récupérées via l'endpoint dédié Govee (select Effet, 40+ scènes selon l'appareil).</li>
  <li>Gestion des particularités Govee : luminosité minimale 1, couleur en entier RGB, scènes à identifiants objet (paramId/id), suppression automatique des commandes inapplicables (température de couleur sur guirlandes RGB, capacités segmentées, mode musique).</li>
  <li>Documentation Market (fr_FR / en_US) et changelog hébergés sur GitHub Pages, liens <code>#language#</code> dans info.json.</li>
</ul>
