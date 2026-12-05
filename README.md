# Badminton · Élève (GAREEPS)

Appli élève hors ligne du lycée Georges Pompidou, sur le modèle de l'appli de tennis de table. Une tablette pour 2 ou 3 élèves, 7 terrains.

**En ligne :** https://yannickdartois-hue.github.io/badminton-eleves/ · démo : `…/badminton-eleves/?demo`

- **Étoile** : grille du coach (codes 0, 1, 2, 3, x), étoile à 7 axes et 4 niveaux (rouge, jaune, vert, vert foncé), pistes de travail.
- **Séance** (1 à 9) : 2 axes, exercice du catalogue GAREEPS badminton (13 thèmes, 44 exercices), niveau atteint vérifié par un observateur, match à thème validé.
- **Poule** : une poule = un terrain. Matchs **au temps** (2 à 6 min, égalité = nul) ou **en points** (1 set de 11, 15 ou 21 ; 2 sets gagnants ; 2 sets secs de 11). Classement : victoire 3, nul 2, défaite 1, forfait 0 ; égalité : matchs entre ex aequo, différence de sets, de points. Format proposé : au temps en séances 1 à 3, en points ensuite, matchs de 4 min en séance 9 (évaluation GAREEPS). Match de 4 min ou plus : à la mi-temps, le chrono s'arrête et le temps mort du coach s'ouvre.
- **Rencontre de binômes** (forme de l'épreuve) : A1–B1, A2–B2, A1–B2, A2–B1, puis le double, en 2 sets secs de 11 ; à 1 set partout, le total des points départage. Mode d'entraînement : la note suit la grille GAREEPS (outil prof).
- **Tableau de marque** : chaque échange = 1 point, le gagnant de l'échange sert, de la droite si son score est pair. Au temps : compte à rebours, pause, « Fin du match ». Codes du coach, projets de jeu, temps mort guidé.
- **Règles** : comptage, service, gestes techniques, code du coach, les 13 matchs à thème.
- **Envoyer** : QR code par élève (+ un pour la poule), ou fichiers JSON à déposer dans le Nuage.

## Illustrations et vidéos
- **Images** : découpées dans le document « BAD cycle complet, dernière version » (fiches GAREEPS) : les 44 exercices des thèmes 1 à 12 et 10 matchs à thème, dans `img/` (`exN.jpg`, `mtN.jpg`), listés dans `images.js` et dans `sw.js` (`IMAGES`). Les matchs à thème 4, 6 et 13 (et les exercices du double D1 à D3) n'ont pas d'image dans le document : l'appli montre le schéma de terrain du cycle.
- **Vidéos** : `videos.js`, chaîne PeerTube `badminton_montpellier` (apps.education.fr), relevée le 29/10/2026 : exercices 1 à 26 et matchs à thème 1 à 6. Exercices 1 à 4 et match à thème 1 : vidéos titrées dans l'ancienne numérotation (« Exo 27-1 », 3 × « Exo 28-2 », « Match à thème 7-1 »), correspondance supposée à vérifier. Une nouvelle vidéo = une ligne à ajouter. Toucher l'image ouvre la vidéo (internet nécessaire).

## Fichiers
- `donnees.js` : données GAREEPS reprises de `cycle-badminton` (cycle-badminton-old.html), sans modification. Le thème 13 (double) vient de l'outil du cycle : le carnet d'origine en a 12.
- `schemas.js` : schémas de terrain, copie de `badminton-donnees.js` du dépôt cycle-badminton.
- `logique.js`, `scan.js`, `qrcode.js`, `jsqr.js` : copiés dans **badminton-prof** ; garder la même version dans les deux dépôts.
- Après une modification : augmenter `CACHE` dans `sw.js`.

QR : `BDE1:` + JSON compact compressé (deflate-raw, base64url). Codes secrets des groupes, copie de secours chiffrée, transfert d'élève, démo : comme l'appli de tennis de table.

## Mise à jour du 29/10/2026
- **Évaluation finale (fiche GAREEPS)** : bouton « 📝 Analyse » sur chaque match (style de jeu et +/– de l'adversaire, ma stratégie, mi-temps et après). Depuis le temps mort : « Noter l'analyse de la mi-temps ». Séances 8 et 9 : « Ma gestion des 15 minutes » (duo, duel). Tout part avec la poule (fichier et QR) et s'affiche dans l'outil prof.
- **Plus de mode « rencontre de binômes »** dans l'appli (la note suit la grille GAREEPS) ; les anciennes rencontres restent lisibles.
- **Charte v1** : `eps-charte-v1.css` et `eps-aide.js` recopiés tels quels depuis `mon-eps/atelier/ecran-de-cours/commun` (source unique). Couleur du badminton du portail (#0e7490). Thème sombre seulement en option (`data-theme="dark"`).
- **Mode d'emploi** : bouton « ? » en haut (texte dans `aide.js`) ; option « Lecture facilitée ».
- **Fichiers partagés avec badminton-prof** : `logique.js`, `scan.js`, `donnees.js`, `qrcode.js`, `jsqr.js`, `eps-aide.js`, `eps-charte-v1.css` — copies identiques, vérifiées par `badminton-prof/tests/circuit.js`.

## Partenaire en Or (05/12/2026) — `eps-or.js`, `or-eleve.js`
Défis coopératifs (idée : « Le Partenaire en Or », EPS Mania). L'onglet **Défis** n'apparaît que les séances cochées par le professeur (outil prof → Défis or → Réglages ; réglage transmis par le QR du jour, champ `po`), ou en démo. Chaque élève touche le niveau réussi (🥉 bronze 1 pt, 🥈 argent 2, 🥇 or 3 ; critères calés sur l'axe GAREEPS « Assurer la continuité du jeu »), puis son partenaire. Partenaire du même groupe : noté pour les deux. Envoi avec la séance : fichier `…_or.json` (`type: "or"`) ou QR « Défis or » (`t:'O'`). `eps-or.js` est identique dans les 6 dépôts (applis élève, outils prof, cycles).
