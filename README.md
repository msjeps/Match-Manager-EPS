# Match Manager EPS

Application PWA de gestion de tournois pour les cours d'EPS (collège & lycée) : sports de raquette/filet au score (tennis de table, badminton, volley...) ou sports collectifs au temps.

100% hors ligne, fichier HTML unique, pensée pour tablettes Android et iPad utilisées en gymnase sans connexion internet.

## Fonctionnalités

- 3 modes de tournoi : poules de niveau, poules + finales, tableau à élimination (têtes de série, petite finale, consolantes)
- Gestion des joueurs : saisie manuelle, liste, import CSV, listes sauvegardées, niveaux 0-5
- Formats de match configurables : au score (1 ou 2 manches gagnantes, 11/15/21/25 points) ou au temps (périodes chronométrées, match nul autorisé)
- Classements automatiques avec départage par confrontation directe
- Absents, forfaits et joueurs ajoutés en cours de tournoi
- File d'attente : tables libres, prochain match libre, table et arbitre suggérés, « Lancer ce match »
- Mode tablette élève (un match, gros boutons, score en tête en vert) et bouton Annuler à plusieurs niveaux
- Fin de tournoi : fenêtre et carte Podium, médailles 🥇🥈🥉 dans les classements, progression et « Reprendre » sur l'accueil
- Sons optionnels (désactivés par défaut) à la validation d'un match et en fin de tournoi
- Interface alignée sur la charte des apps EPS (boutons en pilule, liserés, stepper), thème sombre ou clair, zones tactiles de 44 px
- Ergonomie pour débutants (v2.7) : fil d'étapes, clavier numérique, champs en erreur signalés en rouge, texte de 14 px minimum, navigation au clavier et survol sur PC / Mac, glisser-déposer à la souris, aide intégrée expliquée pas à pas
- Impression / PDF A4 noir et blanc : classements, arbre du tableau, matchs et scores
- Palmarès par classe : cumul des tournois d'une classe (victoires, % victoires, points, podiums)
- Export XLSX (détail des sets et totaux en 2 manches gagnantes), QR code des résultats (lisible par [SCAN EPS](https://apps.outils-eps.fr/scaneps/)), sauvegarde et transfert de tournoi en JSON
- Dispensés et absents : matchs en pause sans rien supprimer, dispensé arbitre toutes les poules, classement provisoire (points par match), clôture « sans eux » ou attente de leurs matchs
- Sauvegarde sur ordinateur : bandeau « résultats non exportés », avertissement à la fermeture, import JSON par glisser-déposer
- Sauvegarde automatique continue (localStorage), résiste aux rotations d'écran et sorties d'app, 100 % hors ligne

Tests : `npm test` (Node 20 ou plus, aucune dépendance), voir [tests/README.md](tests/README.md).

Version actuelle : **2.7.4** (APK `versionCode 31`, publiée en Release GitHub, [téléchargement](https://github.com/msjeps/Match-Manager-EPS/releases/latest/download/MatchManagerEPS.apk)). Détail : [FONCTIONNALITES.md](FONCTIONNALITES.md).

## Documentation du projet

| Fichier | Contenu |
|---|---|
| [FONCTIONNALITES.md](FONCTIONNALITES.md) | Catalogue des fonctions de l'application |
| [CHANGELOG.md](CHANGELOG.md) | Historique des versions (ajouts, corrections, modifications) |
| [android/README.md](android/README.md) | Wrapper APK : contenu, build, signature |
| [tests/README.md](tests/README.md) | Tests Node de la logique (`npm test`) |

## Déploiement

Le fichier suivi par git est `index.html`. C'est la source unique : on l'édite directement, l'APK le recopie automatiquement à chaque build.

Démo en ligne : https://apps.outils-eps.fr/Match-Manager-EPS/

L'APK Android (sources dans `android/`) embarque une copie de `index.html` : voir `android/README.md` pour la resynchronisation et le build.
