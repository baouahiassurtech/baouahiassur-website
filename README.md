# BAOUAHI'ASSUR — Site web (V4)

Site vitrine de l'agence **BAOUAHI'ASSUR** (SanlamAllianz) à Laayayda, Salé.
Page unique, bilingue français / arabe, avec animations et design « liquid glass ».

## Aperçu

Ouvrir `index.html` dans un navigateur, ou lancer un petit serveur local :

```bash
python -m http.server 8080
```

Puis ouvrir <http://localhost:8080>.

## Site en ligne

- **Site** : <https://baouahiassurtech.github.io/baouahiassur-website/>
- **Dépôt** : <https://github.com/baouahiassurtech/baouahiassur-website>

Le site est publié par GitHub Pages depuis la branche `main`. Chaque `git push` relance le déploiement.

## Structure

- `index.html` — page complète (HTML, CSS et JavaScript)
- `img/` — photos, logo, logos partenaires, favicons et image de partage
- `robots.txt` — autorise l'indexation et pointe vers le sitemap
- `sitemap.xml` — page d'accueil du site

## SEO — état actuel

Déjà en place :

- title et meta description ciblés « assurance à Salé / Laayayda »
- balises Open Graph et Twitter avec image de partage 1200 × 630
- canonical et données structurées `InsuranceAgency` + `FAQPage` (JSON-LD)
- section FAQ visible (9 questions) — le contenu existait dans le JS mais n'était pas affiché
- mots-clés locaux et partenaires intégrés naturellement : assurance à Salé, assurance au Maroc, SanlamAllianz, Barid Cash (Al Barid Cash), Lana Cash (LanaCash), NARSA, Western Union, MoneyGram, Ria
- `robots.txt`, `sitemap.xml`, favicons PNG, images en `srcset` + `loading="lazy"`
- un seul H1, hiérarchie de titres propre, `alt` sur toutes les images

À faire dès que le domaine est acheté :

1. Remplacer `https://baouahiassurtech.github.io/baouahiassur-website` par l'URL du domaine dans `index.html` (canonical, `og:url`, `og:image`, `twitter:image`, et `url`/`image`/`logo` du JSON-LD), `robots.txt` et `sitemap.xml`.
2. Connecter le domaine au site (CNAME GitHub Pages ou projet Vercel), puis activer HTTPS.
3. Soumettre le sitemap et vérifier l'indexation dans Google Search Console.
4. Créer / compléter la fiche Google Business Profile avec exactement le même nom, adresse et téléphone (NAP), les horaires et des photos. Demander des avis clients : c'est le levier n°1 pour les recherches locales.
5. Ne pas ajouter l'ancienne copie `v4.html` (hors de ce dossier) : ce dépôt contient déjà la version à publier.

## Améliorations recommandées ensuite

- Créer une page par service (assurance auto, carte grise, transferts) pour cibler des requêtes comme « assurance auto Salé ».
- Passer les cartes de services et les opérateurs en HTML statique (aujourd'hui ils sont générés en JavaScript).
- Prévoir des URLs `/ar/` et `/en/` avec `hreflang` si le référencement arabophone devient un objectif.
