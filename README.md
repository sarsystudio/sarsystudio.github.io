# Site de Sarsy Studio

Site statique publié par GitHub Pages : https://sarsystudio.github.io/

| Page | Fichier |
| :--- | :--- |
| Accueil (FR / EN) | `index.html`, `en/index.html` |
| Soldy Runny : présentation et assistance (FR / EN) | `soldy-runny/index.html`, `soldy-runny/en.html` |
| Politique de confidentialité de Soldy Runny (FR + EN) | `soldy-runny/privacy.html` — **générée**, ne pas modifier à la main |
| Spacy Shooty : page du jeu et assistance (FR + EN) | `spacy-shooty/index.html` — **générée** |
| Spacy Shooty : confidentialité, conditions d'utilisation, suppression du compte (FR + EN) | `spacy-shooty/privacy.html`, `terms.html`, `delete-account.html` — **générées**, ne pas modifier à la main |
| Mentions légales (FR + EN) | `mentions-legales.html` |

- La politique de confidentialité vient de `docs/stores/confidentialite.md` du projet Soldy Runny : après une modification,
  lancer `python tools/make_privacy_page.py` dans le projet du jeu, puis envoyer ce site.
- Charte : titres en Fredoka, textes en Nunito (polices hébergées dans `assets/fonts/`, licence SIL OFL), rouge du cube.
- Les pages de Spacy Shooty viennent de `docs/site/` du projet Spacy Shooty : après une modification, lancer
  `python tools/make_site_pages.py` dans le projet du jeu, puis envoyer ce site. Elles ne sont pas encore liées depuis
  l'accueil (le jeu n'est pas annoncé).
- SIRET ajouté le 06/12/2026 aux mentions légales et à la politique de confidentialité de Soldy Runny.
- `app-ads.txt` (27/12/2026) : déclare le compte AdMob de Sarsy Studio pour tous ses jeux ; il doit rester à la racine.
- `googled69f60bf0037d0a7.html` (27/12/2026) : preuve de propriété du site pour Google Search Console et la Play Console ;
  ne jamais le supprimer.
- `.nojekyll` : GitHub Pages sert les fichiers tels quels.
