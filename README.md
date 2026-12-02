# Site de Sarsy Studio

Site statique publié par GitHub Pages : https://sarsystudio.github.io/

| Page | Fichier |
| :--- | :--- |
| Accueil (FR / EN) | `index.html`, `en/index.html` |
| Soldy Runny : présentation et assistance (FR / EN) | `soldy-runny/index.html`, `soldy-runny/en.html` |
| Politique de confidentialité de Soldy Runny (FR + EN) | `soldy-runny/privacy.html` — **générée**, ne pas modifier à la main |
| Mentions légales (FR + EN) | `mentions-legales.html` |

- La politique de confidentialité vient de `docs/stores/confidentialite.md` du projet Soldy Runny : après une modification,
  lancer `python tools/make_privacy_page.py` dans le projet du jeu, puis envoyer ce site.
- Charte : titres en Fredoka, textes en Nunito (polices hébergées dans `assets/fonts/`, licence SIL OFL), rouge du cube.
- À compléter à l'immatriculation : nom, adresse et SIRET dans les mentions légales et la politique de confidentialité.
- `.nojekyll` : GitHub Pages sert les fichiers tels quels.
