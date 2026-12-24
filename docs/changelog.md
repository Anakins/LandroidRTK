# Changelog

## 1.14.6 (2026-12-24)
- Pannes passagères du cloud Worx ou du réseau (« Serveur Worx indisponible ou injoignable », délai dépassé) : un incident isolé est désormais un **avertissement** dans le journal, plus une erreur. Le plugin réessaie tout seul à la minute suivante ; ce n'est une erreur (remontée dans le centre de messages Jeedom) qu'après 5 échecs consécutifs. Le compteur repart à zéro dès qu'un appel réussit.

## 1.14.5 (2026-11-21)
- Identifiants Worx refusés (HTTP 400/401/403 à l'authentification) : le journal affiche maintenant un message clair (« Identifiants Worx refusés… vérifiez l'e-mail et le mot de passe ») au lieu d'une trace Python de 30 lignes, et la session HTTP est refermée proprement (plus de « Unclosed client session »).
- Les tentatives sont suspendues 15 min après un refus d'identifiants (10 min après une limite de débit), au lieu de réessayer chaque minute (des milliers de tentatives pouvaient bloquer davantage le compte). La reprise est immédiate dès que l'e-mail ou le mot de passe est modifié dans la configuration.

## 1.14.4 (2026-11-09)
- Correctif : une seule notification « ne tondra pas aujourd'hui » par jour. Quand la raison évoluait dans l'après-midi (humidité au-dessus du seuil, puis sous le seuil mais pas assez longtemps, puis fenêtre horaire refermée), chaque changement renvoyait une notification (jusqu'à 3 le même jour). Les raisons humidité, fenêtre refermée et température partagent maintenant la même clé anti-doublon.

## 1.14.3 (2026-11-06)
- Mise en page : le bloc « Durée selon la forme » (onglet Programmation) a maintenant la même largeur que les autres blocs (colonnes 6/12, texte d'aide aligné à droite comme les autres).

## 1.14.2 (2026-11-06)
- L'historique des mesures du temps de tonte garde **15** entrées (5 formes en rotation au maximum × 3 mesures pour la moyenne) au lieu de 30. Les plus anciennes sont retirées à la prochaine mesure.
- Le tableau de l'historique est **repliable** (bouton au-dessus du tableau) ; il est déplié par défaut et le choix est mémorisé dans le navigateur.

## 1.14.1 (2026-11-06)
- Correction de texte : l'onglet Programmation et l'aide indiquent maintenant que **30** mesures du temps de tonte sont conservées (le code les gardait déjà : 10 était un texte resté d'une ancienne version). Aucun changement de comportement par rapport à 1.14.0.

## 1.14.0 (2026-11-06)
- **Durée de tonte selon la forme** (onglet Programmation, sous « Durée de tonte estimée »), deux options à cocher, désactivées par défaut :
  - **Mesurer automatiquement les formes pas encore mesurées** : quand la programmation lance une tonte avec une forme et un angle jamais mesurés, le plugin mesure cette tonte (départ → dernier retour, recharges comprises) et l'ajoute à l'historique, sans notification en plus (repérée « (auto) » dans le tableau). Une forme déjà mesurée, par le bouton ou automatiquement, n'est plus mesurée.
  - **Régler la notification de fin de tonte d'après la forme et l'angle** : l'heure de repli de la notification devient la durée mesurée pour la forme et l'angle de la tonte (moyenne des 3 dernières mesures, mesures de moins de 5 min ignorées) **+ 30 min de marge**. Sans mesure pour cette forme, la durée estimée du réglage s'applique. Cocher cette option coche aussi la mesure automatique (décochable ensuite).
  - Si le robot fournit sa tâche de tonte, la fin reste détectée d'après elle (plus précis) : ces durées servent de repli. La notification indique si la durée est « mesurée » ou « estimée ».
  - L'historique des mesures garde 30 entrées (au lieu de 10) pour conserver la mesure de chaque forme.
  - « Prochaine tonte » affiche la fin estimée d'après la durée mesurée quand l'option est active.
- **Journal des notifications** : chaque envoi indique désormais s'il est transmis (avec le nombre de fichiers joints), ignoré (case décochée) ou impossible (commande introuvable).

## 1.13.0 (2026-11-01)
- **Alternance des formes de coupe** (onglet Programmation, section « Alternance des formes de coupe »). Une liste de 5 formes au maximum (Parallèle, Diamant, Damier ou Naturel, avec un angle de 0 à 359° sauf pour Naturel) ; avant chaque tonte lancée par la programmation, le plugin règle la forme suivante de la liste sur le robot, puis recommence au début. L'option ne peut être activée (et sauvegardée) que si la liste contient au moins une forme valide ; une ligne incomplète bloque la sauvegarde.
  - Le changement n'a lieu que si le robot est à la station, jamais pour une reprise après la pluie (même tonte). Si Worx ne confirme pas, la tonte part avec la forme actuelle (avertissement dans la notification) et la liste n'avance pas.
  - Le réglage passe par l'API de Worx (modification des seuls réglages de la zone de tonte, contours jamais renvoyés) : la carte et la surface tondue du jour sont conservées.
- **Forme et angle dans les notifications** de début et de fin de tonte : « 🧩 Forme de tonte : Diamant, angle 30°. » (Naturel : sans angle). Ce sont les valeurs réellement réglées sur le robot à cet instant, même si elles ont été forcées dans l'application.
- **Prochaine tonte** (onglet Programmation) : affiche aussi la forme prévue (alternance active) ou la forme actuelle du robot.
- Chaque ligne de la liste affiche, comme les autres champs, un ✔ vert ou un ✖ rouge à droite avec la raison (angle entier de 0 à 359°).
- **Tableau du temps de tonte : 🗑️ en bout de ligne** pour supprimer une mesure qui ne vous intéresse pas (confirmation demandée).
- **Annulation de la mesure du temps de tonte renforcée** : une mesure annulée est marquée comme telle ; si un processus (démon, cron) qui avait chargé l'équipement avant le clic réécrivait l'ancien état « en cours », la mesure est supprimée au passage suivant et n'ajoute jamais de ligne à l'historique.
- **Fin de tonte automatique** (notification de fin et mesure du temps de tonte) : le plugin utilise la tâche de tonte du robot (pourcentage tondu, temps restant) au lieu d'une durée à régler. Relevé réel : pendant une recharge en pleine tonte la tâche reste ouverte (ex. 35 % tondu, temps restant figé) ; la tonte n'est finie que quand le robot referme sa tâche et est posé à la station.
  - Notification « fin de tonte » : envoyée dès que le robot a fini (« a terminé la tonte », avec départ, fin et durée recharges comprises), plus de fausse fin pendant une recharge. Abandonnée sans message si la tâche reste ouverte 12 h après le départ (ex. pluie, robot bloqué).
  - Mesure du temps de tonte : se termine dès que la tâche est refermée, sans attendre « chargé à 100 % + N minutes ». Une charge à 100 % avec tâche ouverte n'est plus prise pour la fin.
  - Repli : si le robot ne fournit pas la tâche, les anciennes règles (durée de tonte estimée + 30 min ; 100 % + attente) s'appliquent comme avant.
- Redémarrage du démon nécessaire (nouveaux fichiers Python). À installer de préférence robot à la station.

## 1.12.3 (2026-11-01)
- **Noms des formes de tonte corrigés** d'après les réglages relevés sur un Landroid Vision 4WD (changés dans l'application puis relus) : code 0 = Naturel, 1 = Parallèle, 4 = Diamant, 5 = Damier (les anciens codes supposés 2 et 3 sont retirés). Remplace la 1.12.2, qui avait inversé Diamant et Damier.
- **Naturel n'a pas d'angle** : quand la forme est Naturel, l'angle affiché est effacé au lieu de garder l'ancien (la mesure du temps de tonte n'enregistre plus un angle périmé ; le tableau affiche « — »).
- Redémarrage du démon nécessaire.

## 1.12.1 (2026-11-01)
- **Export des points de la carte : écarts entre contours.** Le fichier indique l'écart minimal en cm entre deux contours proches (zone sans visibilité / zone interdite / bordure du Jardin), ou « se chevauchent ». Un trait jaune relie les deux points les plus proches sur la carte, avec la distance. Pratique pour vérifier un écart voulu entre une zone bleue et une zone interdite.
- **Moins de fausses alertes** : un segment n'est plus signalé comme « saut » qu'à partir de 3 m (et 20 fois le segment médian) : les côtés droits d'un contour ont peu de points et font couramment 1 à 2 m. Un écart de surface n'est signalé que s'il dépasse 5 % et 0,5 m².

## 1.12.0 (2026-10-31)
- **Export de contrôle des points de la carte** : nouveau bouton « Points de la carte » dans l'onglet Carte. Il télécharge un SVG (zoomable) qui dessine TOUS les points enregistrés par Worx pour chaque bordure, reliés dans l'ordre, avec le point de départ (cercle blanc), le sens de parcours, une numérotation régulière et un résumé (nombre de points, périmètre, surface calculée comparée à celle annoncée par Worx). Les anomalies sont repérées en rouge : pic très aigu, points superposés, segment anormalement long, contour qui se croise, surface qui ne correspond pas. Lecture seule : sert à vérifier comment Worx a enregistré les bordures. Un pic ou un doublon isolé est souvent un simple bruit du GPS.

## 1.11.0 (2026-10-31)
- **Zones sans visibilité (bleu-vert de l'application)** : le démon demande maintenant la carte à Worx avec l'en-tête de version `X-Api-Version: 2026-06-09`, qui ajoute ces zones (type 3). Elles sont dessinées en bleu-vert à pointillés dans le widget, l'onglet Carte et l'image PNG, comme dans l'application. Elles ne sont pas comptées dans la surface à tondre. Si Worx refuse l'en-tête, le plugin retombe sur la carte sans ces zones, comme avant.
- Nécessite de redémarrer le démon (la carte est redemandée au redémarrage).

## 1.10.3 (2026-10-31)
- **Mesure du temps de tonte : plus de faux « retour à la station »**. Les statuts « Hors ligne » et « Inconnu » (qui apparaissent quand le démon redémarre ou que la connexion est perdue un instant) sont ignorés par la mesure ; auparavant, un redémarrage du démon pendant que le robot était en charge pouvait ajouter une recharge de trop.

## 1.10.2 (2026-10-31)
- **Mesure du temps de tonte : la forme de tonte** (Parallèle…) est enregistrée avec l'angle, affichée dans une colonne « Forme » du tableau de l'onglet Planification et reprise dans les notifications de début et de fin. Les mesures déjà enregistrées ou en cours au moment de la mise à jour restent valides (forme « ? » pour les anciennes ; pour une mesure en cours, la forme réglée sur le robot à la fin est utilisée).

## 1.10.1 (2026-10-31)
- **Forme du robot sur la carte selon le modèle** (widget, onglet Carte, image PNG) : 4 roues noires (deux de chaque côté) pour le Landroid Vision 4WD, deux grandes roues latérales pour le 2WD et les modèles non reconnus. Le modèle est celui détecté par le plugin (champ « model_type » de l'équipement).

## 1.10.0 (2026-10-31)
- **Surface tondue identique à l'application Worx** : le démon demande à Worx la surface déjà tondue aujourd'hui (la zone vert foncé de l'application) toutes les 2 minutes pendant la tonte, et une dernière fois quand le robot rentre. Elle est dessinée en vert foncé, d'un seul tenant, dans le widget, l'onglet Carte et l'image PNG de fin de tonte, à la place de la trace reconstituée à partir des positions (qui restait en bandes séparées, avec des trous, et se perdait quand le démon était arrêté). Si Worx ne la fournit pas, l'ancienne trace est utilisée comme avant.
- La surface tondue est celle du jour (elle repart de zéro à minuit) ; les zones interdites restent dessinées par-dessus.
- Nécessite de redémarrer le démon.

## 1.9.1 (2026-10-31)
- **Image PNG de fin de tonte** : un en-tête est ajouté **au-dessus** de la carte (l'image est agrandie en hauteur), de même fond qu'elle, avec la date et l'heure puis « Tonte terminée » (vert) ou, si le robot n'a pas fini, la surface et le temps restants (ambre). Plus rien ne masque la trace de tonte.
- **Garde-fou de conservation** : les exports de diagnostic, les images PNG et les restes de génération interrompue sont effacés au bout de 30 jours (contrôle au plus une fois par heure ; la carte et la configuration ne sont jamais touchées).

## 1.9.0 (2026-10-31)
- **Tonte restante, comme dans l'application Worx** (« Restant ») : trois nouvelles commandes, *Tonte restante* (%), *Temps de tonte restant* (min) et *Surface restante* (m²), calculées à partir de la progression et du temps restant que le robot envoie, et de la surface de la zone de la carte. Le temps restant ne compte que la tonte, pas les recharges.
- **Coin de la carte** (widget, onglet Carte et image PNG de fin de tonte) : « Reste 206,2 / 317,2 m² » et « 1 h 41 min · 65 % » pendant la tonte ; « Tonte terminée » une fois finie (jusqu'à minuit). Une notification de fin de tonte reçue avec le robot encore en cours se reconnaît donc à l'image.
- Image PNG : police TrueType du système si elle existe, sinon police intégrée de GD.
- Nécessite de redémarrer le démon (le démon envoie la progression).

## 1.8.2 (2026-10-31)
- **Bug corrigé (téléchargements)** : les boutons « Télécharger » (export de diagnostic et image PNG) restaient bloqués sur le logo Jeedom qui tourne, car Jeedom traitait le lien comme un changement de page. Ils s'ouvrent maintenant dans un nouvel onglet, hors du chargement de page de Jeedom.

## 1.8.1 (2026-10-31)
- **Bug corrigé (notification de fin de tonte périmée)** : une notification en attente depuis plus de 12 h après l'heure prévue (par exemple après une mise à jour du plugin) est abandonnée au lieu d'être envoyée en retard avec une carte qui ne correspond plus.
- **Mesure du temps de tonte** : l'attente à la station, chargé à 100 %, avant de conclure est réglable de 0 à 60 min (30 par défaut), avec contrôle ✓ à côté du champ.
- Mesure du temps de tonte : l'encadré d'avertissement est orange (et non plus rouge).
- Outil interne `worx_helper.py raw <serial>` : relevé de toutes les données du robot (configuration, données temps réel, attributs, statut), anonymisé par défaut, pour comparer avec l'application.

## 1.8.0 (2026-10-31)
- **Mesure du temps de tonte** (onglet Programmation) : un bouton lance le robot et mesure sa durée de tonte, avec les notifications de départ habituelles (qui précisent qu'il s'agit d'une mesure, conditions non vérifiées). La mesure se termine quand le robot, revenu à la station et chargé à 100 %, n'en repart pas pendant 30 min ; elle compte donc bien le dernier retour. Un tableau garde les 10 dernières mesures avec l'angle de coupe, pour comparer plusieurs angles. Une notification de résultat (avec la carte) part vers les destinataires « fin de tonte ».

## 1.7.1 (2026-10-31)
- **Trace du jour conservée** : la trace repart de zéro chaque jour (comme avant), même si la tondeuse rentre charger et repart plusieurs fois dans la journée. Les lignes tondues de la veille disparaissent de la carte dès minuit (la carte, le tour des zones et les zones interdites restent).
- **Bug corrigé (téléchargements)** : le lien « Télécharger » (export de diagnostic, image PNG) tournait dans le vide, la session Jeedom n'étant pas ouverte par le script ; corrigé.
- **Images conservées 30 jours** : chaque image PNG envoyée a son propre nom (`lastmow_<id>_<date>-<heure>.png`, dossier `data/map/` du plugin) et n'est plus effacée ni écrasée par la suivante : les anciennes notifications (Jeedom Connect…) gardent leur image. Les images de plus de 30 jours sont supprimées automatiquement.
- Journal : la fin de tonte écrit une ligne quand la notification part (statut du robot, image jointe ou non) et, en debug, pourquoi elle attend.
- Journal : chaque sortie et chaque retour du robot à la station est écrit (niveau info), avec la durée passée hors de la station.
- **Bug corrigé (notification de fin de tonte jamais envoyée sans la page de configuration ouverte)** : la vérification n'était appelée que par l'affichage des conditions de la page de configuration. Elle est maintenant faite à chaque passage du cron (toutes les 5 min), même si la programmation est désactivée. Le journal indique l'heure prévue au départ de la tonte.

## 1.7.0 (2026-10-11)
- **Notification de fin de tonte avec la carte en image** : nouvelle case « Reçoit "fin de tonte" (carte envoyée au format PNG) » dans les notifications du planificateur (désactivée par défaut). Le message reprend le récapitulatif habituel avec émojis (🏁 fin, ⏱️ horaires, météo, 🌡️ température, 💧 humidité, 🔋 batterie). Si le robot est encore au travail à ce moment-là (tonte, retour…), la notification attend (abandon après 12 h) ; en erreur, en pause, inactif ou à la station, elle part tout de suite. Elle est envoyée une seule fois, les jours où le planificateur a lancé une tonte, à l'heure de départ + durée de tonte paramétrée + 30 min. L'image PNG est dessinée par PHP (extension GD, déjà requise par Jeedom) et jointe via l'option `files` de la commande de notification. Si l'image ne peut pas être créée, seul le texte est envoyé (raison dans les logs).
- **Trace plus large** : les traits de tonte sont deux fois plus épais (widget, onglet Carte et image PNG), pour supprimer l'effet « zèbre » sur les bords.
- Onglet Carte : bouton « Enregistrer l'image (PNG) » pour créer et télécharger l'image à la demande.

## 1.6.4 (2026-10-11)
- Widget : les informations du haut sont alignées en haut de leur colonne (au lieu d'être centrées verticalement).
- Aide du plugin (`docs/fr_FR/index.md`) : ajout d'une courte section « Carte ».

## 1.6.3 (2026-10-11)
- **Bug corrigé (widget : la carte restait en bas, toujours)** : la structure réelle du widget Jeedom 4.x sépare les commandes par des `<div class="break"></div>` (et non des `<br/>`) dans une zone `div.cmds` ; le plugin ne reconnaissait donc jamais les informations du haut et se rabattait systématiquement sur « carte en bas ». Corrigé, et validé cette fois sur un widget fabriqué à partir des gabarits et des feuilles de style du cœur de Jeedom (rendu vérifié en petit widget, en très grand widget et avec l'option de centrage vertical).
- **Grand widget** : le tableau deux colonnes occupe toute la largeur de la zone des commandes (au lieu de se réduire à son contenu et de rester au milieu) ; les informations sont centrées dans la colonne de gauche, la carte dans celle de droite.

## 1.6.2 (2026-10-11)
- **Widget en deux colonnes** : les informations du haut (Dernière synchro … Pluie détectée) sont regroupées dans la colonne de gauche d'un tableau, et la mini carte occupe la colonne de droite. Le reste du widget (boutons, mode festif, programmation et ses valeurs centrées, curseurs) reste dessous, inchangé, ce qui raccourcit nettement le widget. Tant que la carte n'est pas disponible, la colonne de droite n'existe pas et les informations gardent toute la largeur.
- **Taille du widget** : à la première apparition (ou disparition) de la carte, le plugin demande à Jeedom de recalculer la taille et la position du widget (`jeedomUtils.positionEqLogic`), puis ne le refait plus aux rafraîchissements de 30 s pour ne pas faire bouger le dashboard.
- Sécurité de la mise en page : le tableau n'est construit que si les 14 informations sont retrouvées d'un seul tenant dans le widget ; si l'ordre des commandes a été modifié ou si le HTML est inattendu, la carte est simplement ajoutée en bas, et dans tous les cas le contenu d'origine du widget n'est jamais altéré (vérifié par test : en retirant le tableau, le widget est strictement identique à celui de Jeedom).
- Bug corrigé : l'insertion de repli (carte en bas) pouvait s'arrêter au mauvais endroit quand le widget contient plusieurs scripts.

## 1.6.1 (2026-10-11)
- **Bug corrigé (widget : ligne vide en haut et bouton « Rafraîchir » disparu)** : la vignette était insérée tout en haut du widget, ce qui décalait l'en-tête du widget par défaut (et masquait son bouton « Rafraîchir »). Elle est maintenant insérée **en fin de widget**, juste avant la fermeture du bloc principal : l'en-tête et le reste du widget par défaut sont strictement identiques à ceux de Jeedom (vérifié par test). Le conteneur n'occupe plus aucune place (ni marge) tant que l'image n'est pas chargée.
- **Bug corrigé (erreur 401 sur `core/php/LandroidRTKMap.php`)** : la session Jeedom n'était pas démarrée par ce point d'accès, donc l'utilisateur était vu comme non connecté. Il charge désormais l'authentification du cœur de Jeedom (comme les autres pages de plugin).

## 1.6.0 (2026-10-11)
- **Retrait de la barre d'état (batterie + WiFi) et du signal WiFi** : la barre en haut du widget, la commande « Signal WiFi » et toute la logique de lecture du WiFi sont supprimés. La commande « Batterie » du plugin est inchangée. La commande « Signal WiFi » créée par les versions 1.4.x est **supprimée automatiquement** à la mise à jour.
- **Carte dans le widget, refaite sans JavaScript** : la vignette (recadrée sur le jardin, rafraîchie toutes les 30 s) est maintenant une **simple image** dessinée par Jeedom (`core/php/LandroidRTKMap.php`) et placée en haut du widget. Elle ne dépend plus d'aucun script dans la page du dashboard (qui pouvait ne pas être exécuté selon la version de Jeedom, d'où une vignette absente). Elle se recharge d'elle-même (attributs `onload` / `onerror` de l'image), se cache tant qu'aucune carte n'est disponible, et s'arrête si le widget est retiré de la page. Option **« Masquer la carte du widget »** conservée.
- Le dessin serveur reproduit exactement le rendu de l'onglet Carte (vérifié par comparaison automatique des deux rendus).
- Accès : l'image n'est servie qu'à un utilisateur connecté ayant le droit de voir l'équipement ; aucune clé d'API dans le widget.
- Nettoyage : l'action ajax `getMapWidget`, le script du widget et le mode incrémental de `getMapData` (ajoutés en 1.5.0) sont supprimés. Aucun changement du planificateur, des libellés de statut (stations) ni des erreurs.

## 1.5.1 (2026-10-11)
- **Bug corrigé (onglet Carte, « Chargement de la carte… » après F5)** : après un rechargement de la page, l'identifiant de l'équipement n'est pas encore connu quand l'onglet s'affiche, et l'événement d'affichage de l'onglet est déjà passé : rien ne se chargeait avant un clic sur « Rafraîchir ». Le chargement réessaie maintenant jusqu'à ce que l'équipement soit connu, et démarre aussi si l'onglet est déjà visible.
- **Bug corrigé (vignette absente du widget)** : si Jeedom insère le widget dans la page en deux temps, le premier rafraîchissement trouvait le conteneur absent et arrêtait définitivement la mise à jour. Le premier chargement est maintenant différé (0,7 s puis 3 s) et le minuteur ne s'arrête qu'après plusieurs absences consécutives. Si la carte ne peut pas s'afficher, une courte ligne grise en donne la raison (accès refusé, serveur injoignable, carte pas encore reçue) au lieu de ne rien montrer.
- **Diagnostic (« Signal WiFi : inconnu »)** : le message unique écrit dans les logs quand aucun signal WiFi n'est trouvé indique maintenant aussi les **valeurs** candidates rejetées (une puissance de signal n'est pas une donnée personnelle ; aucune coordonnée), pour voir si le robot envoie une valeur dans un format inattendu.

## 1.5.0 (2026-10-11)
- **Nouveauté (carte dans le widget)** : une vignette de la carte s'affiche sous la barre batterie/WiFi du widget Dashboard et mobile. Elle est **recadrée sur le jardin** (zones et station, avec une petite marge) et fait environ la moitié de la grande carte de l'onglet. Position et cap du robot ainsi que la trace du jour sont **rafraîchis toutes les 30 s** (pause quand l'onglet du navigateur est caché). Rien n'est affiché tant qu'aucune carte n'a été reçue.
- Économie de bande passante : la géométrie du jardin n'est retéléchargée que si elle a changé, la trace est transmise en incrémental (seulement les nouveaux points).
- Nouvelle option d'équipement **« Masquer la carte du widget »** (page de configuration de l'équipement) ; décochée par défaut.
- Sécurité : la vignette utilise une action ajax en lecture seule (`getMapWidget`) réservée aux utilisateurs connectés ayant le droit de voir l'équipement ; la clé d'API du plugin n'est jamais placée dans le widget.
- Aucun changement du comportement existant (stations, erreurs, planification) : le planificateur est strictement identique.

## 1.4.4 (2026-10-11)
- **Amélioration (diagnostic de la trace)** : l'onglet Carte affiche maintenant « trace du jour : N points affichés / M enregistrés » avec une explication. La trace se construit à partir des positions reçues **depuis le (re)démarrage du démon** (le cloud Worx ne fournit aucun historique) ; elle reste donc vide les premières minutes de tonte, et il faut au moins 2 points pour tracer un segment. Si l'enregistrement échoue (droits d'écriture sur le dossier temporaire de Jeedom), l'erreur est signalée dans l'onglet (« écriture impossible … ») sans coordonnée, et effacée dès que l'écriture refonctionne.

## 1.4.3 (2026-10-11)
- **Amélioration (diagnostic de la carte)** : quand l'onglet Carte affiche « Aucune carte reçue », il indique maintenant **pourquoi** (ligne « diagnostic du démon ») : identifiant de carte absent de la configuration du robot (avec les noms des clés présentes), téléchargement refusé par le service Worx (code HTTP ou type d'erreur), ou envoi à Jeedom refusé. Jusque-là ces échecs étaient silencieux. La cause est aussi écrite **une seule fois** dans les logs LandroidRTK. Aucune coordonnée ni jeton n'apparaît dans ces messages.
- Un démon non redémarré depuis la mise à jour est reconnu (aucun diagnostic reçu) et signalé comme tel dans l'onglet.
- Le téléchargement de la carte réessaie toutes les 5 minutes après un échec (toutes les 30 minutes après un succès), et immédiatement si l'identifiant de carte change.

## 1.4.2 (2026-10-11)
- **Bug corrigé (« Signal WiFi : inconnu »)** : le signal WiFi n'était lu que dans un seul champ de la télémétrie (`rsi`), absent sur certains modèles/micrologiciels. Il est désormais recherché dans l'ordre : `rssi`/`rsi` de la télémétrie, bloc `wifi.rsi` du robot, puis WiFi de l'appareil auquel le robot est relié (module NearLink, par exemple la station). Les valeurs invalides (0, positives, hors plage) sont ignorées au profit de la source suivante.
- **Amélioration (diagnostic)** : si aucune source ne fournit de valeur, le démon écrit **une seule fois** dans les logs la liste des **noms** de clés de télémétrie reçues (jamais leurs valeurs, aucune coordonnée), pour identifier où se trouve le signal sur ce modèle. Rappel : le démon doit être redémarré après une mise à jour du plugin pour que la nouvelle commande « Signal WiFi » reçoive des valeurs.

## 1.4.1 (2026-10-11)
- **Bug corrigé (onglet Carte vide)** : la carte RTK était conservée dans le cache de Jeedom, ce qui pouvait la perdre ou la tronquer selon sa taille et le moteur de cache, et laissait l'onglet vide. Elle est désormais enregistrée **dans un fichier du dossier du plugin** (`data/map/`, comme un plugin caméra le fait pour ses images), avec écriture atomique, et à défaut de droits d'écriture dans le dossier temporaire de Jeedom (le cache n'est plus qu'un dernier recours). Testé avec une carte de plus de 1 Mo.
- **Amélioration (diagnostic)** : quand la carte est absente ou ne contient aucune zone reconnue, l'onglet Carte indique précisément pourquoi : rappel de redémarrer le démon après une mise à jour, lieu et taille du stockage, et, si la carte est reçue mais vide, sa structure (noms des clés et nombre d'éléments par couche, sans aucune coordonnée).

## 1.4.0 (2026-10-11)
- **Nouveau : barre d'état en haut du widget** (dashboard et mobile) : niveau de batterie (jauge, pourcentage, éclair pendant la charge) et force du signal WiFi (4 barres + dBm), avec couleurs vert/orange/rouge. Mise à jour en direct sans recharger la page, en se greffant sur le mécanisme natif de Jeedom sans remplacer le gestionnaire du widget par défaut. En cas de moindre problème, le widget par défaut s'affiche inchangé.
- **Nouvelle commande « Signal WiFi »** (`wifi_rssi`, en dBm), masquée sur le widget (représentée par les barres). Créée automatiquement sur les équipements existants à la mise à jour du plugin — sans relancer « Synchroniser » et **sans modifier aucune commande déjà présente**.
- **Nouveau : onglet « Carte »** : plan du jardin (zones, îlots, exclusions, station), position et cap du robot, passages du jour. La géométrie est téléchargée par le démon (au démarrage, puis toutes les 30 min ou quand l'identifiant de carte change) ; le dessin est fait côté navigateur en SVG, sans fond de plan externe. Aucune coordonnée n'est écrite dans les journaux.
- **Nouveau : bouton « Exporter les données de diagnostic »** (onglet Carte) : génère un zip **anonymisé** (coordonnées décalées en conservant formes et distances, identifiants masqués) dans `plugins/LandroidRTK/data/diagnostic/`, téléchargeable depuis l'interface — pour diagnostiquer la carte ou un nouveau modèle sans exposer le jardin.
- **Amélioration : erreurs et statuts traduits** : tous les codes d'erreur connus de `pyworxcloud` (dont ceux propres aux modèles Vision/RTK : erreur d'accostage, zone ou station inaccessible, exploration de la pelouse nécessaire, pente trop forte, caméra, etc.) sont traduits, d'abord par **identifiant d'erreur** (indépendant de la version de la librairie) puis par description en repli. Les statuts jusque-là affichés en anglais (inactive, zonage, coupe des bordures, recherche de zone, franchissement de bordure, exploration de la pelouse...) sont traduits aussi. **Aucun libellé déjà traduit n'a changé**, en particulier « Dans la station » et « En charge », que la programmation compare pour savoir si le robot est déjà à la station (sécurité pluie) : ils sont verrouillés et vérifiés. La notion d'erreur active (qui déclenche la notification d'erreur) n'est pas modifiée : seule l'étiquette affichée change.
- **Confidentialité (journaux)** : les dumps bruts `_debug_raw_cfg` / `_debug_raw_dat`, ajoutés temporairement pour le diagnostic de la coupe intelligente, contenaient la position RTK précise du jardin et se retrouvaient dans les journaux de debug (donc dans les extraits partagés pour du support). Ils sont retirés de la sortie du script, et les journaux masquent désormais toute position. Le démon n'envoie plus non plus ces champs de diagnostic à Jeedom toutes les 10 secondes.

## 1.3.0 (2026-10-04)
- **Amélioration** : la notification "pas de tonte" indique maintenant la **date de la prochaine tonte prévue** (ligne `📅 Prochaine tonte prévue le jj/mm/aaaa.`, juste sous l'annonce), comme sur RoboProg — au plus tôt le lendemain, ou plus tard si l'espacement entre deux tontes n'est pas encore écoulé (dernière tonte + espacement). Dans le cas "espacement", elle remplace l'ancien rappel "il est programmé pour tondre tous les X jours. La dernière tonte était le Y", désormais remplacé par un simple "l'espacement prévu entre deux tontes n'est pas encore écoulé".
- **Bug corrigé (préventif)** : `$INFO_COMMANDS`, `$ACTION_COMMANDS` et `$MODEL_LABELS`, déclarées en `public static` sur la classe `LandroidRTK` (qui hérite d'`eqLogic`), sont transformées en constantes de classe (`const`). Le cœur de Jeedom (`DB::getFields`) parcourt toutes les propriétés de la classe via la réflexion PHP — sans filtrer par visibilité ni exclure le statique, seuls les noms commençant par `_` sont ignorés — et les prend pour des colonnes de la table `eqLogic` à insérer (erreur `Unknown column '…' in 'field list'` à la création d'un équipement, constatée sur RoboProg avec le même schéma). Une constante n'est pas une propriété pour la réflexion : aucun changement fonctionnel, risque supprimé.

## 1.2.0 (2026-09-23)
- **Bug corrigé (installation)** : l'installation des dépendances échouait sur les systèmes en Python < 3.10 (ex. Debian 11, Python 3.9) avec l'erreur `dataclass() got an unexpected keyword argument 'slots'`. En cause : `pyworxcloud` (>= 6.1.0) utilise `@dataclass(slots=True)` dans `schedule_codec.py`, une syntaxe Python 3.10+, importée systématiquement même si cette fonctionnalité (Schedule CRUD) n'est pas utilisée par ce plugin. Épingler une ancienne version n'était pas une option viable : aucune version ne combine à la fois l'absence de `slots=True` (< 6.1.0) et le nom de méthode actuel `set_party_mode` (>= 6.2.0, utilisé par `worx_helper.py`) — geler la version aurait cassé le mode festif. Corrigé en retirant automatiquement ce paramètre (optimisation mémoire uniquement, sans impact fonctionnel) juste après l'installation de `pyworxcloud`, dans `resources/install_apt.sh`.
- **Ajustement (largeur, généralisé)** : réduction de `col-sm-9` à `col-sm-6` sur les 6 descriptions de champ restantes ("Marge avant l'heure de fin", "Durée de tonte estimée", "Délai avant redémarrage après pluie", "Seuil minimum"/"Seuil maximum" température, "Capteur de pluie externe"), pour qu'elles s'arrêtent à la largeur de la colonne de saisie au lieu d'aller jusqu'au bord droit de la page. Même ajustement que sur RoboProg.
- **Bug corrigé (alignement, cause réelle trouvée)** : le décalage `col-sm-offset-3` seul ne suffisait pas quand la ligne précédente comportait des colonnes à pourcentages non ronds (ex. `col-sm-4`/`col-sm-1`/`col-sm-2`/`col-sm-2` = 33,33%/8,33%/16,66%/16,66%, cas du "Capteur de pluie externe") — l'arrondi cumulé pouvait laisser un espace résiduel perturbant le retour à la ligne. Ajout d'un `clear:both` sur toutes les descriptions `col-sm-offset-3` des deux plugins, pour garantir qu'elles démarrent toujours sur une nouvelle ligne quel que soit l'arrondi des colonnes précédentes.
- **Bug corrigé (alignement)** : 5 descriptions n'étaient pas alignées sous leur champ, contrairement aux autres — "Durée de tonte estimée", "Délai avant redémarrage après pluie", "Seuil minimum"/"Seuil maximum" de température (pas de 3ᵉ colonne, technique de décalage fragile qui dépend du nombre exact de colonnes précédentes), et "Marge avant l'heure de fin" (qui a un aperçu dans sa 3ᵉ colonne, mais enchaînait directement sur `col-sm-9` sans aucun décalage, donc collée à gauche). Toutes corrigées avec `col-sm-offset-3`, qui décale explicitement de 3 colonnes indépendamment de ce qui précède. Vérifié qu'aucun autre `col-sm-9` sans offset ne subsiste dans le fichier. Même correctif que sur RoboProg.
- **Bug corrigé** : les notifications Discord (via JeedomBot) perdaient leurs retours à la ligne dès qu'une ligne du message se terminait par un espace (ex. valeur "Condition météo" brute renvoyée avec un espace en fin de chaîne par le capteur) — un espace en tout dernier caractère avant le saut de ligne empêchait ce dernier de fonctionner côté Discord. Corrigé en supprimant automatiquement ce seul espace terminal (et uniquement lui — pas un trim complet, les espaces internes utilisés pour aligner du texte en colonnes sont préservés) juste avant l'envoi de toute notification. Même correctif que sur RoboProg.
- **Amélioration** : le champ "Titre" des notifications affiche désormais en direct le nom de l'équipement (tondeuse) comme suggestion (ex. `WORX - TONTE` au lieu de `(nom de la tondeuse) - TONTE`), mis à jour en temps réel si vous modifiez le nom de l'équipement. Même principe que sur RoboProg.
- **Bug corrigé (important)** : une fois la fenêtre horaire de tonte fermée pour la journée, la notification "pas de tonte" (raison humidité, météo, température ou batterie) n'était en réalité **jamais envoyée** — le contrôle de plage horaire sortait en silence avant même d'atteindre les vérifications qui déclenchent cette notification. Seule la raison "espacement entre tontes" fonctionnait (vérifiée avant ce contrôle). Corrigé : l'évaluation continue désormais après la fermeture de la fenêtre pour déterminer la vraie raison et la notifier normalement. Ajout au passage d'un nouveau motif "window_closed" pour le cas rare où toutes les conditions finissent par être réunies mais après la fermeture de la fenêtre (pas de démarrage hors-plage, notification + nouvel essai le lendemain).

## 1.1.0 (2026-09-05)
- Mode festif (état "Activé"/"Désactivé" + boutons Activer/Désactiver), juste au-dessus du bouton Rafraichir.
- Lecture de l'état de la coupe intelligente des bordures ("Activée"/"Désactivée"), juste en dessous de la hauteur de coupe.
- **Programmation automatique de tonte** (nouvel onglet dédié) : plage horaire, espacement entre tontes, sécurité pluie (capteur natif du robot et/ou capteur externe), seuil et délai d'humidité, plage de température min/max (protection gel et canicule), seuil de batterie minimum, condition météo (via un plugin météo tiers), notifications personnalisables (Discord, appli mobile...).
- Tableau "État des conditions de démarrage" en haut de l'onglet Programmation (quand elle est active) : détail condition par condition (OK/Non) pour comprendre en un coup d'œil ce qui bloque un démarrage.
- Aperçu en direct de l'heure limite de démarrage ("Dernier départ : HH:MM") à côté du réglage de marge, recalculé à chaque modification.
- Interruption automatique en cas de pluie pendant une tonte en cours, avec délai d'attente réglable (20 à 120 min) avant nouvelle tentative.
- Vérification systématique de la batterie avant tout démarrage (y compris après une reprise post-pluie) : évite d'envoyer un ordre de démarrage que Worx refuserait silencieusement faute de batterie suffisante.
- Notification "pas de tonte" (avec la raison) envoyée à la fermeture de la fenêtre de tonte du jour plutôt qu'en pleine nuit, avec une case "Reçoit 'pas de tonte'" par destinataire pour choisir qui la reçoit.
- Notification d'erreur robot (case "Reçoit 'erreur robot'" par destinataire) : envoyée si une même erreur persiste plus de 3 minutes, avec le libellé de l'erreur.
- Détection automatique des équipements manquants (ex: plugin météo tiers désinstallé) : la programmation ne tente jamais de démarrer dans ce cas, avec avertissement dans le Centre de Messages Jeedom et directement dans l'onglet Programmation.
- Widget dashboard dédié : boutons Activer/Désactiver, curseurs réglables (marge, espacement, seuil d'humidité), estimation de la prochaine tonte.
- Boutons de débogage (forcer la dernière tonte à hier, marquer la tonte du jour comme faite, réinitialiser l'anti-doublon des notifications "pas de tonte") pour faciliter les tests.
- Correction : le sélecteur de la commande "code météo" était restreint aux commandes de sous-type "numérique", cachant les commandes texte contenant un nombre (cas fréquent selon les plugins météo).
- **Bug corrigé** : le suivi du délai d'humidité (compteur avant de considérer la pelouse assez sèche) était remis à zéro uniquement pendant la plage horaire de tonte. Si l'humidité remontait au-dessus du seuil en dehors de cette fenêtre (la nuit par exemple), le compteur n'était jamais réinitialisé et pouvait rester périmé, faisant croire à tort que le délai était déjà écoulé. Le suivi tourne désormais à chaque cycle, quelle que soit l'heure.
- Le compteur de délai d'humidité est réinitialisé automatiquement si le seuil est abaissé (plus strict) ; il est conservé si le seuil est relevé (plus permissif).
- La notification de démarrage de tonte affiche désormais depuis combien de temps l'humidité est passée sous le seuil (ex: "65% (depuis 42 min)").
- **Correction** : `resolveCmd()` acceptait un simple ID numérique tapé au clavier comme commande valide (pouvant coïncider par erreur avec une vraie commande). Seul le format tag Jeedom complet `#[Objet][Équipement][Commande]#` est désormais accepté.
- **Nouveau champ "Durée de tonte estimée"** (30 à 360 min, défaut 120), distinct de la marge : la marge était utilisée à tort pour déterminer la fenêtre "tonte en cours" servant à filtrer les fausses alertes pluie (ex: robot sans garage dont le capteur se déclenche des heures après la fin réelle de la tonte). Ce champ dédié corrige cette confusion.
- Ajout d'une ligne "Statut" (tonte en cours, avec temps restant estimé) dans le tableau "État des conditions de démarrage".
- Ajout de courtes descriptions au-dessus du tableau de notifications, expliquant à quoi correspond chaque case à cocher.
- La ligne "Statut" du tableau des conditions regroupe maintenant en un seul endroit l'état pluie en cours, le délai post-pluie restant, et la tonte en cours (auparavant sur deux lignes séparées "Aucune pluie détectée"/"Pas en attente post-pluie").
- **Réaction instantanée** : en plus du cron toutes les 5 minutes (conservé comme filet de sécurité), le plugin réagit désormais immédiatement au changement de valeur de n'importe quelle commande surveillée (capteur pluie externe, humidité, température, condition météo), via le mécanisme `listener` natif de Jeedom — sans attendre le prochain passage cron.
- **Correction** : la notification "pas de tonte" (quand seule la condition météo bloque) affichait un emoji pluie fixe (🌦️) au lieu de refléter la vraie condition actuelle (ex: "Couvert" affichait la pluie au lieu d'un nuage). Utilise maintenant `getEmoji()` comme partout ailleurs.
- **Correction** : la sécurité pluie (retour forcé à la station + notification "il pleut, rentre à sa base") se déclenchait même les jours sans tonte programmée, alors que le robot était déjà à sa station — le bloc ne vérifiait pas le statut réel du robot avant d'agir. Il vérifie maintenant le statut remonté par le daemon Worx ("Dans la station"/"En charge") et ne fait plus rien si le robot y est déjà.
- `getEmoji()` complétée avec les codes WeatherAPI.com manquants pour orage/bruine/pluie/neige (ne couvrait que les codes OpenWeatherMap). Ajout de deux catégories supplémentaires, finalement conservées : 😶‍🌫️ brume/brouillard/poussière/fumée, 🌪️ tornade/vent violent.

## 1.0.0
- Version initiale : synchronisation des tondeuses Worx Vision, commandes info/action, cron de rafraîchissement automatique.
