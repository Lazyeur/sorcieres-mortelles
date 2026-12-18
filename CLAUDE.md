# Sorcières Mortelles — contexte projet

Site statique bilingue FR/EN, https://sorcieres-mortelles.fr. L'utilisateur écrit en français : répondre en français.

## Structure
- `build.js` : générateur sans dépendance, `content/` (Markdown) + `static/` → `dist/`. Menu, newsletter, commentaires, balises de partage, versionnage du cache `?v=` (empreinte md5 CSS/JS).
- `config.json` : email, url, web3forms, commentaires (bool), brevo (URL formulaire sibforms).
- `static/js/main.js` (langue, Web3Forms, dialog newsletter, commentaires), `static/css/style.css`.
- `lib/commentaires.js` + `functions/api/commentaires.js`, `functions/api/moderer.js` : commentaires maison (D1 `DB`, modération par mail Brevo avec liens signés HMAC).
- `workers/publication-programmee.js` : Worker Cloudflare, cron `5 23 * * *`, appelle le deploy hook. `.github/workflows/publication-programmee.yml` = filet de sécurité.
- Publications datées dans le futur cachées au build (heure de Paris) ; `APERCU=1` pour les voir en local.
- `newsletter-modele.html`, `lettres/` : modèles de mails Brevo.
- `stickers/` : QR codes et stickers (générés hors site).

## Hébergement et services
- Cloudflare Pages (build `node build.js`, sortie `dist`, NODE_VERSION=20), secrets BREVO_API_KEY, SECRET_MODERATION. DNS chez Cloudflare, domaine OVH.
- Web3Forms (contact), Brevo (lettre magique, double opt-in, attribut LANGUE), Cloudflare Web Analytics.
- Netlify et Cusdis : abandonnés, ne pas les réintroduire.

## Outils sur ce PC
- Pas de Node : `ELECTRON_RUN_AS_NODE=1 "$HOME/AppData/Local/Programs/Microsoft VS Code/Code.exe" build.js`.
- Captures / rendus SVG→PNG : Chrome headless. Images : PowerShell + System.Drawing.
- Toujours `git fetch` / rebase avant de pousser : l'utilisateur publie aussi des articles directement sur GitHub. Fins de ligne LF.
