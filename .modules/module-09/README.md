Parfait, on attaque le cœur “prod-ready” 👇
Voici **/module 9 — SSR & SEO** (Angular 20, Hydration, meta/OG/Twitter, JSON-LD `Course`, `sitemap.xml`, `robots.txt`, canonicals, préchargements). À coller tel quel dans `./modules/module-09/README.md`.

---

# 📘 Module 9 — SSR & SEO (Angular 20 + Hydration)

## 🎯 Objectifs SMART

- **Spécifique** : Activer **SSR + Hydration** sur TaskFlow et livrer un socle **SEO complet**.
- **Mesurable** : pages publiques indexables, **Lighthouse SEO ≥ 95**, **FID rapide** grâce à la hydration.
- **Atteignable** : `ng add @angular/ssr`, snippets prêts à l’emploi.
- **Réaliste** : Canonical, OG/Twitter, JSON-LD `Course`, `sitemap.xml`, `robots.txt`.
- **Temporel** : 1 semaine (~8 h).

---

## 🗂 Plan de leçon

1. Activer SSR & Hydration
2. Title/Meta dynamiques via `route.data`
3. Open Graph / Twitter Cards
4. JSON-LD `Course` (site de formation)
5. Canonical, sitemap, robots
6. Bonnes pratiques & pièges SSR

---

## 1) Activer **SSR & Hydration**

```bash
# Ajoute Universal + config builders + scripts
ng add @angular/ssr
```

Scripts (vérifie/ajoute dans `package.json`) :

```json
{
  "scripts": {
    "dev:ssr": "ng serve --ssr",
    "build:ssr": "ng build && ng run taskflow:server",
    "serve:ssr": "node dist/taskflow/server/server.mjs",
    "prerender": "ng run taskflow:prerender"
  }
}
```

- **dev** : `npm run dev:ssr` (render côté serveur + hydration).
- **build** : `npm run build:ssr` puis `npm run serve:ssr`.
- **prerender** : génère des HTML statiques pour routes connues (landing, /formation, etc.).

> ⚠️ **Naming Angular 20** : root = `src/app/app.ts` + `app.html`.
> Universal crée `server.ts`/`main.server.ts` & le builder `server`.

---

## 2) **Title** & **Meta** par route (SEO de base)

Dans tes routes (ex. `app.routes.ts`) :

```ts
import { Routes } from '@angular/router';

export const routes: Routes = [
  { path: '', redirectTo: 'tasks', pathMatch: 'full' },

  {
    path: 'formation',
    loadComponent: () => import('./pages/formation/formation').then((m) => m.FormationPage),
    data: {
      title: 'Formation Angular 20 — Débutant → Avancé',
      description:
        'Apprenez Angular moderne (Standalone, Signals, SSR, PWA) avec projets fil rouge et tests.',
    },
  },

  // … autres routes publiques (landing, contact, etc.)
];
```

Dans `src/app/app.ts`, applique `Title` & `Meta` à chaque navigation :

```ts
import { Component, inject } from '@angular/core';
import { Title, Meta } from '@angular/platform-browser';
import { ActivatedRoute, NavigationEnd, Router } from '@angular/router';
import { filter } from 'rxjs/operators';

@Component({
  selector: 'app-root',
  standalone: true,
  templateUrl: './app.html',
  styleUrls: ['./app.scss'],
})
export class App {
  private title = inject(Title);
  private meta = inject(Meta);
  private router = inject(Router);
  private route = inject(ActivatedRoute);

  constructor() {
    this.router.events.pipe(filter((e) => e instanceof NavigationEnd)).subscribe(() => {
      let r = this.route;
      while (r.firstChild) r = r.firstChild;
      const data = r.snapshot.data as { title?: string; description?: string };
      if (data?.title) this.title.setTitle(`TaskFlow — ${data.title}`);
      if (data?.description) {
        this.meta.updateTag({ name: 'description', content: data.description });
      }
    });
  }
}
```

---

## 3) **Open Graph** & **Twitter Cards**

Toujours dans l’**App** (au même moment que Title/Meta) :

```ts
if (data?.title) {
  this.meta.updateTag({ property: 'og:title', content: `TaskFlow — ${data.title}` });
  this.meta.updateTag({ name: 'twitter:title', content: `TaskFlow — ${data.title}` });
}
if (data?.description) {
  this.meta.updateTag({ property: 'og:description', content: data.description });
  this.meta.updateTag({ name: 'twitter:description', content: data.description });
}
// Valeurs par défaut globales (met ton image absolue)
this.meta.updateTag({ property: 'og:type', content: 'website' });
this.meta.updateTag({ name: 'twitter:card', content: 'summary_large_image' });
this.meta.updateTag({ property: 'og:image', content: 'https://ton-domaine.com/og-image.jpg' });
this.meta.updateTag({ name: 'twitter:image', content: 'https://ton-domaine.com/og-image.jpg' });
```

> Astuce : pour des pages **cours** spécifiques, surcharge `data.ogImage` et applique-la.

---

## 4) **JSON-LD** `Course` (site de formation)

Crée un service minimal pour **injecter le JSON-LD** (ajout/replace d’un `<script type="application/ld+json">`).

`src/app/core/jsonld.service.ts`

```ts
import { Injectable, inject } from '@angular/core';
import { DOCUMENT } from '@angular/common';

@Injectable({ providedIn: 'root' })
export class JsonLdService {
  private doc = inject(DOCUMENT);

  set(id: string, data: unknown) {
    const type = 'application/ld+json';
    const elId = `jsonld-${id}`;
    let el = this.doc.getElementById(elId) as HTMLScriptElement | null;
    if (!el) {
      el = this.doc.createElement('script');
      el.type = type;
      el.id = elId;
      this.doc.head.appendChild(el);
    }
    el.text = JSON.stringify(data);
  }
}
```

Dans une **page publique** (ex. `FormationPage`) :

```ts
import { Component, inject, OnInit } from '@angular/core';
import { JsonLdService } from '../../core/jsonld.service';

@Component({
  selector: 'app-formation',
  standalone: true,
  templateUrl: './formation.html',
})
export class FormationPage implements OnInit {
  private jsonld = inject(JsonLdService);

  ngOnInit() {
    this.jsonld.set('course', {
      '@context': 'https://schema.org',
      '@type': 'Course',
      name: 'Formation Angular 20 — Débutant → Avancé',
      description: 'Apprentissage projet-driven : Standalone, Signals, SSR, PWA, tests.',
      provider: {
        '@type': 'Organization',
        name: 'AB-Digital',
        sameAs: 'https://ton-domaine.com',
      },
      courseCode: 'ANG20-TF',
      inLanguage: 'fr-FR',
      educationalCredentialAwarded: 'Certificate of Completion',
      offers: {
        '@type': 'Offer',
        price: '499.00',
        priceCurrency: 'EUR',
        availability: 'https://schema.org/InStock',
        url: 'https://ton-domaine.com/formation',
      },
    });
  }
}
```

> **Pourquoi JSON-LD ?** Lisible par Google, affiche potentiellement des **rich snippets** (cours, prix, provider).

---

## 5) **Canonical**, `sitemap.xml`, `robots.txt`

### 5.1 Canonical

Dans `index.html`, ajoute une balise (mise à jour dynamique possible) :

```html
<link rel="canonical" href="https://ton-domaine.com/" id="canonical" />
```

Et dans `App`, mets-la à jour à chaque navigation :

```ts
const link = document.getElementById('canonical') as HTMLLinkElement | null;
if (link) link.href = `https://ton-domaine.com${this.router.url}`;
```

### 5.2 `robots.txt` (racine `src/robots.txt`)

```
User-agent: *
Allow: /

Sitemap: https://ton-domaine.com/sitemap.xml
```

Ajoute la copie dans assets (`angular.json` → `"assets": ["src/robots.txt", "src/favicon.ico", "src/assets"]`).

### 5.3 `sitemap.xml`

**Option A — statique** : `src/sitemap.xml` simple :

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url><loc>https://ton-domaine.com/</loc></url>
  <url><loc>https://ton-domaine.com/formation</loc></url>
  <url><loc>https://ton-domaine.com/contact</loc></url>
</urlset>
```

**Option B — dynamique côté SSR** : route Express dans `server.ts` :

```ts
import { APP_BASE_HREF } from '@angular/common';
import express from 'express';
export function app(): express.Express {
  const server = express();
  const distFolder = join(process.cwd(), 'dist/taskflow/browser');

  server.get('/sitemap.xml', (_req, res) => {
    res.type('application/xml').send(
      `<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url><loc>https://ton-domaine.com/</loc></url>
  <url><loc>https://ton-domaine.com/formation</loc></url>
  <url><loc>https://ton-domaine.com/contact</loc></url>
</urlset>`
    );
  });

  // … le reste du serveur SSR généré par Angular
  return server;
}
```

---

## 6) **Préconnect/Preload** & perf perçue

Dans `index.html` **au-dessus du fold** :

```html
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link rel="dns-prefetch" href="https://fonts.gstatic.com" />
<link rel="preload" as="image" href="/assets/hero.webp" imagesrcset="/assets/hero.webp 1x" />
```

- Utilise des **images WebP/AVIF**, dimensions fixes (évite **CLS**).
- Ajoute `rel="preload"` pour la **police** critique (si nécessaire), sinon préfère `font-display: swap`.

---

## 7) **Pièges SSR** & bonnes pratiques

**A. Pas d’accès direct à `window/document` côté serveur**
Utilise `isPlatformBrowser` :

```ts
import { inject, PLATFORM_ID } from '@angular/core';
import { isPlatformBrowser } from '@angular/common';

const platformId = inject(PLATFORM_ID);
if (isPlatformBrowser(platformId)) {
  // Du code navigateur uniquement
}
```

**B. Rendu déterministe**

- Pas de contenu aléatoire (`Math.random()`), de date “now” **dans le template**.
- Si nécessaire, calcule côté composant et conserve la valeur pour l’hydration.

**C. Mismatch hydration**

- Évite de rendre conditionnellement des noeuds selon des infos **uniquement browser**.
- Utilise `@defer (on interaction/viewport)` pour reporter les blocs sensibles.

**D. Routes privées**

- N’SSR que les pages publiques (landing, formation, contact). Les pages “compte” restent **CSR**.

---

## 🧪 Vérification & KPI

### Lighthouse (Chrome DevTools)

- **SEO ≥ 95**, **Best Practices ≥ 90**, **Performance ≥ 85** (local).
- Vérifie présence des meta **title/description**, **OG** et **canonical**.

### Test E2E rapide (Playwright) — SSR présent ?

```ts
import { test, expect } from '@playwright/test';

test('landing SSR a du contenu HTML avant JS', async ({ request }) => {
  const res = await request.get('http://localhost:4200/formation');
  const html = await res.text();
  expect(html).toContain('Formation Angular 20');
  // Vérifie le JSON-LD présent dans le HTML SSR
  expect(html).toContain('"@type":"Course"');
});
```

---

## 📝 Exercice noté

1. Ajoute la page **/formation** avec `data.title/description`, OG/Twitter et **JSON-LD Course**.
2. Mets en place **canonical** dynamique + `robots.txt` + `sitemap.xml`.
3. **Prerender** la landing et `/formation`, déploie et vérifie **Lighthouse SEO ≥ 95**.

**Barème (10 pts)**

- Meta dynamiques + OG/Twitter (4)
- JSON-LD `Course` valide (3)
- Canonical + robots + sitemap + prerender (3)

---

## ❓ Quiz (10 QCM/QR + corrigé)

1. Quelle commande active SSR sur Angular 20 ? → `ng add @angular/ssr` ✅
2. La **Hydration** sert à… → Connecter le HTML SSR aux composants interactifs côté client ✅
3. Où définir `title/description` par page ? → `route.data` + service `Title/Meta` ✅
4. Deux familles de meta sociales ? → **Open Graph** & **Twitter Cards** ✅
5. Quel format pour le balisage structuré ? → **JSON-LD** ✅
6. À quoi sert `link rel="canonical"` ? → Éviter le contenu dupliqué, indiquer l’URL maître ✅
7. Fichier pour autoriser l’indexation ? → `robots.txt` ✅
8. Génération de pages HTML statiques par routes connues ? → **Prerender** ✅
9. Accès à `window` côté SSR ? → **Non**, il faut **isPlatformBrowser** ✅
10. Vrai/Faux : Toutes les pages doivent être SSR. → **Faux** (public → SSR, privé → CSR) ✅

---

## ♿ Accessibilité (bonus SEO)

- Titres hiérarchisés (`h1` unique), liens descriptifs.
- Attributs `alt` utiles, contrastes AA.
- Breadcrumbs (si sites multi-niveaux) → `schema.org/BreadcrumbList`.

---

## ✅ Critères de réussite

- Build SSR OK, contenu visible **sans JS**.
- Meta/OG/Twitter/JSON-LD corrects et **rendus dès SSR**.
- Canonical/sitemap/robots en place.
- Lighthouse SEO **≥ 95** sur pages publiques.

---

Tu veux que je prépare le **/module 10 — PWA & Offline** (Service Worker, manifest, caching stratégies, “install app”, offline fallback) pour compléter l’expérience et booster la perf perçue ?
