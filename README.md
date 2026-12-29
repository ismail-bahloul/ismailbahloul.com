# ismailbahloul.com

Page personnelle — **Ismaïl Bahloul**, ingénieur systèmes Linux & DevOps.

Une seule page, en français (`/`) et en anglais (`/en/`), monochrome, sans
JavaScript : la marque, une courte présentation
et quelques liens. C'est tout, volontairement.

## Stack

- **Astro** (sortie statique)
- **Cloudflare Pages** (build à chaque push sur `main`)

## Développement

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # génère dist/
npm run preview  # sert dist/ localement
```

## Structure

```text
├── public/
│   ├── cv.pdf              # CV publié (voir plus bas)
│   ├── cv-en.pdf           # le même, en anglais
│   ├── _headers            # en-têtes de sécurité
│   ├── _redirects          # anciennes URLs (/projets, /cv) → 301
│   ├── logo.svg            # logo, version encre
│   ├── logo-white.svg      # logo, version blanche (thème sombre)
│   ├── favicon.png
│   ├── apple-touch-icon.png
│   ├── og.png              # carte de partage
│   ├── og-en.png           # la même, en anglais
│   ├── robots.txt
│   └── sitemap.xml
└── src/
    ├── layouts/Base.astro   # head, SEO, JSON-LD
    ├── pages/index.astro    # la page, en français
    ├── pages/en/index.astro # la même, en anglais (à tenir à jour ensemble)
    └── styles/global.css    # monochrome, clair/sombre automatique
```

Le thème est sombre, monochrome, sans couleur d'accent ni police distante.

## Déploiement

Le projet Pages `ismailbahloul-com` est relié au repo : chaque push sur `main`
déclenche le build et la mise en ligne.

```bash
npm run deploy   # déploiement manuel, via wrangler (secours)
```

Le workflow `.github/workflows/ci.yml` vérifie seulement que le build passe.
Node est imposé par `.nvmrc` (24) : Astro refuse les versions antérieures à
22.23.4.

Le domaine est branché dans **Cloudflare Pages → Custom domains**, et une
Redirect Rule renvoie `www` vers l'apex en 301.

## Publier le CV

Le PDF vient du pipeline `job-applier` (RenderCV), pas de ce repo :

```bash
# dans job-applier
./job publish     # rend profiles/generaliste/cv.yaml sans téléphone et copie le PDF ici
./job publish generaliste-en   # idem en anglais, vers cv-en.pdf
```

Puis commit + push, et le site se reconstruit.

## Règle de contenu

Tout ce qui est écrit ici doit être **vrai et vérifiable**. Ce site est une
preuve, pas un argumentaire.
