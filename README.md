# BAOUAHI'ASSUR — Site web (V4)

Site vitrine de l'agence **BAOUAHI'ASSUR** (SanlamAllianz) à Laayayda, Salé.
Page unique, bilingue français / arabe, avec animations et design « liquid glass ».

## Aperçu

Ouvrir `index.html` dans un navigateur, ou lancer un petit serveur local :

```bash
python -m http.server 8080
```

Puis ouvrir <http://localhost:8080>.

## Structure

- `index.html` — page complète (HTML, CSS et JavaScript)
- `img/` — photos, logo, logos partenaires et favicons
- `robots.txt` — autorise l'indexation

## SEO — état actuel

Déjà en place :

- title et meta description ciblés « assurance à Salé / Laayayda »
- balises Open Graph et Twitter
- données structurées `InsuranceAgency` + `FAQPage` (JSON-LD)
- section FAQ visible (5 questions) — le contenu existait dans le JS mais n'était pas affiché
- `robots.txt`, favicons PNG, images en `srcset` + `loading="lazy"`
- un seul H1, hiérarchie de titres propre, `alt` sur toutes les images

À faire dès que le domaine est acheté :

1. Dans `index.html`, décommenter le bloc « Après achat du domaine » et remplacer `VOTRE-DOMAINE` (canonical, `og:url`, `og:image` → `img/og-image.jpg`, `twitter:image`). Passer aussi `image` et `logo` du JSON-LD en URLs absolues.
2. Créer un `sitemap.xml` à la racine avec l'URL absolue, puis ajouter `Sitemap: ...` dans `robots.txt`.
3. Déployer en HTTPS et vérifier l'indexation dans Google Search Console.
4. Créer / compléter la fiche Google Business Profile avec exactement le même nom, adresse et téléphone (NAP), les horaires et des photos. Demander des avis clients : c'est le levier n°1 pour les recherches locales.
5. Ne pas ajouter l'ancienne copie `v4.html` (hors de ce dossier) : ce dépôt contient déjà la version à publier.

## Améliorations recommandées ensuite

- Créer une page par service (assurance auto, carte grise, transferts) pour cibler des requêtes comme « assurance auto Salé ».
- Passer les cartes de services et les opérateurs en HTML statique (aujourd'hui ils sont générés en JavaScript).
- Prévoir des URLs `/ar/` et `/en/` avec `hreflang` si le référencement arabophone devient un objectif.
