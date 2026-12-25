# Chapelle pour rabbit r1

Création r1 de l’app **Chapelle** : la prière quotidienne en français, sur l’écran 240 × 282 du r1, sans navigateur de téléphone.

## Ce qu’elle contient

- **Évangile du jour** (API AELF, messe du jour, texte en français, lecture à voix haute si le r1 le permet, jour précédent / suivant).
- **Prie en Chemin · aujourd’hui** : la méditation audio du jour, lue depuis `jours.json` du dépôt.
- **Musique** : playlists YouTube Taizé, Glorious (Ruah) et Fraternité de Tibériade (lecture en ligne, publicité possible).
- **Temps de prière** : 5 / 15 / 30 / 45 / 60 min en silence, accords doux puis silence, ou **Relire ma journée** avec musique douce, cloche, écran tamisé après 20 s.

## Navigation sur le r1

- **Toucher** : choisir un bouton.
- **Roue** : faire défiler le contenu (événements `scrollUp` / `scrollDown` du SDK creations).
- **Bouton latéral** : réveille l’écran tamisé.

## Installation

L’adresse de la création :

`https://dmarquesgasparsj.github.io/chapelle/r1/`

Sur le r1 : **carte Créations → Ajouter via QR code**, puis scanner le QR `qr-install.png` (généré depuis le JSON `title`, `url`, `description`, `iconUrl`, `themeColor` attendu par le SDK creations). Sans QR, ouvrir l’adresse ci-dessus sur le r1.

## Limites connues

- Une création est un site statique : pas de serveur. Elle lit l’API AELF, `jours.json` (GitHub) et YouTube en ligne.
- Pas de Grèce ni de sélecteur de messe multiple : le bouton « Autre messe › » apparaît seulement quand le jour a plusieurs évangéliques.
- La création « créations » du SDK r1 s’adresse au r1 sous son ancien logiciel ; sous **r1 rebirth**, il faut demander à OS3 de la refaire comme programme r1.
