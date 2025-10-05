Parfait, on clôture la série 💥
Voici **/module 12 — CI/CD & Déploiement** (GitHub Actions + Vercel/Firebase), prêt à coller dans `./modules/module-12/README.md`.

---

# 📦 Module 12 — CI/CD & Déploiement (GitHub Actions + Vercel / Firebase)

## 🎯 Objectifs SMART

- **Spécifique** : Mettre en place une **CI complète** (lint + tests + build + E2E) et un **déploiement continu**.
- **Mesurable** : chaque PR passe la CI ; **main** déployée automatiquement (Vercel **ou** Firebase).
- **Atteignable** : Workflows GitHub fournis (copier/coller).
- **Réaliste** : Angular 20 + SSR + PWA, Node 22, caches npm, artefacts build.
- **Temporel** : 1 semaine (~8 h).

---

## ✅ Pré-requis (vérification express)

`package.json` (extraits conseillés) :

```json
{
  "scripts": {
    "start": "ng serve",
    "build": "ng build --configuration production",
    "lint": "ng lint",
    "test": "jest --passWithNoTests",
    "e2e": "playwright test",
    "dev:ssr": "ng serve --ssr",
    "build:ssr": "ng build && ng run taskflow:server",
    "serve:ssr": "node dist/taskflow/server/server.mjs",
    "prerender": "ng run taskflow:prerender"
  },
  "engines": { "node": ">=22" }
}
```

`playwright.config.ts` (recommandé pour SSR en CI) :

```ts
webServer: {
  command: 'npm run dev:ssr',
  port: 4200,
  timeout: 120_000,
  reuseExistingServer: true
}
```

---

## 🧪 Workflow 1 — **CI** (lint + tests + build + e2e)

Crée `.github/workflows/ci.yml` :

```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]

jobs:
  ci:
    runs-on: ubuntu-latest
    timeout-minutes: 20
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Use Node 22
        uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'npm'

      - name: Install deps
        run: npm ci

      - name: Lint
        run: npm run lint

      - name: Unit tests (Jest)
        run: npm test -- --ci

      - name: Build app (browser)
        run: npm run build

      - name: Build SSR
        run: npm run build:ssr

      - name: Upload dist as artifact
        uses: actions/upload-artifact@v4
        with:
          name: dist
          path: dist/taskflow

  e2e:
    runs-on: ubuntu-latest
    needs: ci
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'npm'
      - name: Install deps
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps
      - name: E2E (Playwright, SSR dev server)
        run: npm run e2e
```

> Astuce : garde **E2E** dans un job séparé pour paralléliser et isoler les flakies.

---

## 🚀 Workflow 2 — **Déploiement : Vercel** (SSR / Prerender)

### A. Secrets à ajouter dans GitHub (Settings → Secrets → Actions)

- `VERCEL_TOKEN` : token personnel Vercel
- `VERCEL_ORG_ID` : ID de ton org
- `VERCEL_PROJECT_ID` : ID du projet

> Récupérables avec `npx vercel link` et `npx vercel whoami` en local, ou via dashboard.

### B. Fichier `vercel.json` (pragmatique)

Deux modes selon ton besoin :

**Mode 1 — SSR Node** (fonction serverless)
_(simple si ton SSR est “stateless” et que tu acceptes la latence serverless)_

```json
{
  "version": 2,
  "builds": [
    { "src": "dist/taskflow/server/server.mjs", "use": "@vercel/node" },
    { "src": "dist/taskflow/browser/**", "use": "@vercel/static" }
  ],
  "routes": [
    { "src": "/(.*)\\.(css|js|png|jpg|jpeg|webp|svg|ico)", "dest": "dist/taskflow/browser/$1.$2" },
    { "src": "/(.*)", "dest": "dist/taskflow/server/server.mjs" }
  ]
}
```

**Mode 2 — Prerender + Static**
_(SI tes pages publiques sont pré-rendues via `prerender`, ultra rapide & économique)_

```json
{
  "version": 2,
  "builds": [{ "src": "dist/taskflow/browser/**", "use": "@vercel/static" }],
  "routes": [{ "src": "/(.*)", "dest": "dist/taskflow/browser/$1" }]
}
```

### C. Workflow `.github/workflows/deploy-vercel.yml`

```yaml
name: Deploy — Vercel

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'npm'

      - name: Install deps
        run: npm ci

      - name: Build SSR & browser
        run: |
          npm run build
          npm run build:ssr

      - name: Pull Vercel env
        run: npx vercel pull --yes --environment=production --token=${{ secrets.VERCEL_TOKEN }}

      - name: Build with Vercel (uses prebuilt dist)
        run: npx vercel build --prod --token=${{ secrets.VERCEL_TOKEN }}

      - name: Deploy to Vercel
        run: npx vercel deploy --prebuilt --prod --token=${{ secrets.VERCEL_TOKEN }}
        env:
          VERCEL_PROJECT_ID: ${{ secrets.VERCEL_PROJECT_ID }}
          VERCEL_ORG_ID: ${{ secrets.VERCEL_ORG_ID }}
```

> 💡 Si tu restes en **SSR**, garde des pages critiques **prérendues** (landing, formation) pour accélérer le TTFB perçu.

---

## 🌐 Workflow 3 — **Déploiement : Firebase Hosting** (SSR + PWA)

### A. Installation & init (local)

```bash
npm i -D firebase-tools
npx firebase login
npx firebase init hosting
# (optionnel) init functions si tu veux une SSR via Cloud Functions
```

### B. `firebase.json` (SSR via function “ssr”)

**Option SSR Cloud Functions** (ESM, Node 18+/22) :

```json
{
  "hosting": {
    "public": "dist/taskflow/browser",
    "ignore": ["**/.*", "**/node_modules/**"],
    "rewrites": [{ "source": "**", "function": "ssr" }]
  },
  "functions": {
    "runtime": "nodejs18"
  }
}
```

`functions/index.mjs` (emballe l’Express Angular Universal)

```js
import * as functions from 'firebase-functions/v2/https';
import express from 'express';
import { fileURLToPath } from 'url';
import { dirname, join } from 'path';

// Import du serveur généré par Angular (ESM)
const __dirname = dirname(fileURLToPath(import.meta.url));
const dist = join(__dirname, '..', 'dist', 'taskflow');
const { app: angularExpressApp } = await import(join(dist, 'server', 'server.mjs'));

const server = express();
server.use(angularExpressApp());

export const ssr = functions.onRequest({ region: 'europe-west1' }, server);
```

> Alternative plus simple : **prerender** et hosting **statique** (sans functions) si SSR non nécessaire partout.

### C. Secrets GitHub

- **Soit** `FIREBASE_TOKEN` (via `npx firebase login:ci`, legacy)
- **Soit** `FIREBASE_SERVICE_ACCOUNT` (JSON service account, recommandé)

### D. Workflow `.github/workflows/deploy-firebase.yml`

```yaml
name: Deploy — Firebase Hosting

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    timeout-minutes: 25
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'npm'

      - name: Install deps
        run: npm ci

      - name: Build SSR & browser
        run: |
          npm run build
          npm run build:ssr

      - name: Deploy to Firebase (Hosting + Functions)
        uses: FirebaseExtended/action-hosting-deploy@v0
        with:
          repoToken: ${{ secrets.GITHUB_TOKEN }}
          firebaseServiceAccount: ${{ secrets.FIREBASE_SERVICE_ACCOUNT }}
          channelId: live
          projectId: your-firebase-project-id
```

> Si tu ne déploies **que** du statique (prerender) : remplace la réécriture vers function par
>
> ```json
> { "source": "**", "destination": "/index.html" }
> ```
>
> et supprime la partie **functions**.

---

## 🔐 Variables d’environnement (build & runtime)

- **Build-time** (Angular) : variables injectées via fichiers d’environnements (`environment.ts`) ou **tokens** (`ENV`) utilisés dans tes services (ex `apiUrl`).
- **CI** : expose-les en **secrets** puis **export** dans le workflow si nécessaire :

```yaml
- name: Set env
  run: |
    echo "API_URL=${{ secrets.API_URL }}" >> $GITHUB_ENV
```

- **SSR runtime** (Vercel/Firebase) : définis les **env vars** côté provider (Dashboard) pour éviter de re-builder à chaque changement sensible.

---

## 📈 Observabilité & qualité post-déploiement (bonus)

- **Logs** SSR (Vercel/Firebase) → surveille erreurs 5xx.
- **Sentry** front + SSR (source maps upload lors du build).
- **Lighthouse CI** (ou PageSpeed cron) sur les pages publiques.
- **Uptime** : ping des routes clés (landing, /formation, /tasks).

---

## 📝 Exercice noté

1. Active le workflow **CI** et bloque la fusion tant que la CI n’est pas verte (branch protection).
2. Mets en place **UN** des deux déploiements (Vercel **ou** Firebase) et expose l’URL publique.
3. Ajoute un job **Lighthouse CI** (ou un simple step `npx @lhci/cli autorun`) qui commente le score perf/SEO sur chaque PR.

**Barème (10 pts)**

- CI complète (lint + UT + build + E2E) (4)
- Déploiement auto sur `main` (4)
- Score Lighthouse commenté sur PR (2)

---

## ❓ Quiz (10 QCM/QR + corrigé)

1. Quel Node runtime cible pour Angular 20 en CI ? → **Node 22** ✅
2. Pourquoi séparer job **E2E** de la **CI** principale ? → Paralléliser et isoler l’instabilité ✅
3. Quelle commande build SSR ? → `npm run build:ssr` ✅
4. Vercel : trois secrets nécessaires ? → `VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID` ✅
5. Firebase : meilleur secret recommandé ? → **`FIREBASE_SERVICE_ACCOUNT`** ✅
6. Où uploader le bundle comme artefact ? → `dist/taskflow` ✅
7. Playwright en CI : pourquoi `--with-deps` ? → Installe les dépendances système des navigateurs ✅
8. Prerender vs SSR ? → **Prerender** = HTML statique à build, **SSR** = rendu à la volée ✅
9. Où placer la réécriture Firebase pour SSR ? → `firebase.json` → `hosting.rewrites` vers `function: ssr` ✅
10. Vrai/Faux : on peut déployer **sans** tests unitaires. → **Faux** (bonne pratique = CI bloquante) ✅

---

## ♿ Accessibilité & SEO (rappel en prod)

- Vérifie l’ordre du focus et les contrastes sur le **site déployé**.
- Garde les meta **title/description** cohérents par route (SSR + Hydration OK).
- Ajoute un **sitemap** et un **robots.txt** accessibles à l’URL finale.

---

## ✅ Critères de réussite

- **CI** 100 % automatisée (lint, UT, build, E2E).
- **CD** actif (Vercel **ou** Firebase), URL publique stable.
- Pipeline reproductible, secrets isolés, artefacts archivés.

---

Si tu veux, je peux te générer **les fichiers prêts-à-commiter** (workflows YAML + `vercel.json` + `firebase.json` + `functions/index.mjs`) en un seul bloc, adaptés à **ton** choix (Vercel ou Firebase). Tu préfères lequel ?
