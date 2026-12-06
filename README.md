# La pierre d’infamie de Corte

Expérience de visite autour de la *lapide d’infamia* de Corte (1765), la pierre qui condamne Giambattista, dit Piscaino, l’assassin du général Gian Pietro Gaffori (2 octobre 1753).

## Deux pages

| Page | Rôle |
|---|---|
| `index.html` : **Devant la pierre** | L’expérience ouverte par le QR code, face à la plaque. Une minute et demie, en plein écran : une voix raconte, la caméra glisse et zoome sur la ligne gravée dont elle parle, des sous-titres suivent. Toucher à droite pour avancer, à gauche pour revenir. À la fin, une « lampe » à promener sur la pierre. |
| `histoire/` : **Monument d’éternelle infamie** | L’histoire complète, en récit qui défile sur la pierre : dix chapitres, le texte intégral avec sa traduction, une chronologie, le contexte et les sources. |

## Fichiers

- `plaque.jpg` : photographie de la pierre, partagée par les deux pages.
- `audio/s1.mp3` à `audio/s5.mp3` : la narration, une piste par étape. Les instants de chaque phrase sont inscrits dans `index.html` (constante `DATA`), qui règle sous-titres et mouvements de caméra.

La narration est une voix de synthèse neuronale (modèle Kokoro, licence Apache 2.0) : voix française pour le récit, voix italienne pour les citations gravées. Pour la remplacer par un enregistrement humain, garder le même découpage en cinq pistes et ajuster les instants `at` dans `DATA`.

## Publier

Settings → Pages → Source : branche `main`, dossier racine. Le site est alors en ligne à l’adresse `https://<compte>.github.io/pierre-infamie-corte/`.

En local : `python3 -m http.server 8000` dans ce dossier, puis http://localhost:8000.

## Sources

- Carlo Bitossi, « Assassinio politico o vendetta? La morte di Gian Pietro Gaffori e la rivoluzione corsa (1753) », 2019.
- Ville de Corte, *Corti – Storia è Patrimoniu*, 2020.

## QR code

`qr/QR-pierre-infamie-corte.svg` (impression) et `.png` renvoient à https://dooms750.github.io/pierre-infamie-corte/. Imprimer en noir sur blanc, au moins 3 cm de côté.
