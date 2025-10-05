Parfait, on passe au **/module 10 — PWA & Offline**.
À coller tel quel dans `./modules/module-10/README.md`.

---

# 📘 Module 10 — PWA & Offline (Service Worker, Manifest, Caching, “Install App”)

## 🎯 Objectifs SMART

- **Spécifique** : Transformer TaskFlow en **PWA** installable, **offline-ready** avec cache d’assets + cache API.
- **Mesurable** : Lighthouse **PWA ≥ 90**, app **installable**, lecture de tâches **hors-ligne** + file d’attente simple pour actions.
- **Atteignable** : `ng add @angular/pwa`, `ngsw-config.json` prêt à l’emploi, snippets A2HS & bannière réseau.
- **Réaliste** : Stratégies de cache **assets** (cache-first) & **API** (network-first avec fallback), page **offline**.

---

## 🗂 Plan de leçon (indicatif)

1. Installation & configuration **PWA** (manifest, icônes, thème)
2. **Service Worker Angular** : `ngsw-config.json` (assetGroups, dataGroups)
3. Page **Offline** + navigation fallback
4. **A2HS** (Add-To-Home-Screen) : bannière d’installation
5. **Bannière réseau** (online/offline) via signals
6. File d’attente **offline** (créations en attente → relecture en ligne)
7. Tests & Lighthouse (PWA score)

---

## 1) Installer la PWA (Angular 20)

```bash
ng add @angular/pwa
```

Cela génère :

- `src/manifest.webmanifest`
- `ngsw-config.json`
- Icônes dans `src/assets/icons/`
- Activation du **Service Worker** en prod

**Scripts utiles** :

```json
{
  "scripts": {
    "build:prod": "ng build --configuration production",
    "serve:dist": "npx http-server dist/taskflow/browser -p 4200"
  }
}
```

> Le SW ne s’active **qu’en build prod** servi via HTTP. Lance `serve:dist` pour tester.

---

## 2) Manifest (personnalise ton branding)

`src/manifest.webmanifest` (extrait — adapte nom/couleurs/icônes) :

```json
{
  "name": "TaskFlow — Angular 20",
  "short_name": "TaskFlow",
  "description": "Gérez vos tâches, même hors-ligne. PWA Angular 20.",
  "start_url": "/tasks",
  "display": "standalone",
  "background_color": "#0b132b",
  "theme_color": "#1c2541",
  "icons": [
    { "src": "assets/icons/icon-192x192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "assets/icons/icon-512x512.png", "sizes": "512x512", "type": "image/png" }
  ]
}
```

---

## 3) Service Worker : stratégies de cache

`ngsw-config.json` (modèle prêt) :

```json
{
  "index": "/index.html",
  "assetGroups": [
    {
      "name": "app",
      "installMode": "prefetch",
      "updateMode": "prefetch",
      "resources": {
        "files": ["/favicon.ico", "/index.html", "/*.css", "/*.js"]
      }
    },
    {
      "name": "assets",
      "installMode": "lazy",
      "updateMode": "lazy",
      "resources": {
        "files": ["/assets/**", "/*.(png|jpg|jpeg|webp|svg)"]
      }
    }
  ],
  "dataGroups": [
    {
      "name": "api-tasks",
      "urls": ["/api/tasks", "/api/tasks/**"],
      "cacheConfig": {
        "strategy": "freshness",
        "maxSize": 100,
        "maxAge": "1h",
        "timeout": "3s"
      }
    },
    {
      "name": "images-remote",
      "urls": ["https://cdn.example.com/images/**"],
      "cacheConfig": {
        "strategy": "performance",
        "maxSize": 50,
        "maxAge": "7d"
      }
    }
  ],
  "navigationUrls": ["/**", "!/**/*.*", "!/api/**"]
}
```

- **assets/app** : **cache-first** (prefetch pour app shell).
- **API** (`/api/tasks`) : **network-first** (freshness) avec **fallback** cache si offline.
- **navigationUrls** : fallback SPA → `/index.html` (hors `/api`).

> Adapte le préfixe API (`/api`) selon ton `ENV.apiUrl` (proxy recommandé en dev/SSR).

---

## 4) Page Offline + route dédiée

Crée une page minimaliste pour les navigations sans réseau.

```bash
ng g c pages/offline --standalone
```

`src/app/pages/offline/offline.ts`

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-offline',
  standalone: true,
  templateUrl: './offline.html',
  styleUrls: ['./offline.scss'],
})
export class OfflinePage {}
```

`offline.html`

```html
<section class="offline" aria-labelledby="offline-title">
  <h2 id="offline-title">Mode hors-ligne</h2>
  <p>Vous êtes hors-ligne. Les pages visitées et les données en cache restent disponibles.</p>
  <p>Réessayez quand la connexion revient.</p>
</section>
```

`app.routes.ts` (optionnel : route `/offline`)

```ts
import { Routes } from '@angular/router';
export const routes: Routes = [
  // ...
  {
    path: 'offline',
    loadComponent: () => import('./pages/offline/offline').then((m) => m.OfflinePage),
  },
];
```

> Le **SW** renverra déjà `index.html` pour les routes SPA (fallback). Cette page sert d’**expérience dédiée** si tu rediriges vers `/offline` côté app lorsque `!online`.

---

## 5) A2HS — bannière “Installer l’app”

`src/app/core/a2hs.service.ts`

```ts
import { Injectable } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class A2HSService {
  private deferred: any = null;

  init() {
    window.addEventListener('beforeinstallprompt', (e: Event) => {
      e.preventDefault();
      this.deferred = e;
      // Notifie l’UI (via un event custom ou un signal selon ton archi)
      document.dispatchEvent(new CustomEvent('a2hs-available'));
    });
  }

  async prompt() {
    if (!this.deferred) return false;
    const e = this.deferred as any;
    this.deferred = null;
    await e.prompt();
    const { outcome } = await e.userChoice;
    return outcome === 'accepted';
  }
}
```

`src/app/components/install-prompt/install-prompt.ts`

```ts
import { Component, signal, effect, inject } from '@angular/core';
import { A2HSService } from '../../core/a2hs.service';

@Component({
  selector: 'app-install-prompt',
  standalone: true,
  template: `
    @if (available()) {
    <aside class="install">
      <p>Installer TaskFlow sur votre appareil ?</p>
      <button type="button" (click)="install()">Installer</button>
      <button type="button" (click)="dismiss()">Plus tard</button>
    </aside>
    }
  `,
})
export class InstallPrompt {
  private a2hs = inject(A2HSService);
  available = signal(false);

  constructor() {
    this.a2hs.init();
    document.addEventListener('a2hs-available', () => this.available.set(true));
  }

  async install() {
    const ok = await this.a2hs.prompt();
    this.available.set(false);
    // Optionnel : toast “Installé !”
  }
  dismiss() {
    this.available.set(false);
  }
}
```

Intègre `<app-install-prompt />` dans `app.html` (ou landing).

---

## 6) Bannière réseau (online/offline) via **Signals**

`src/app/core/network.service.ts`

```ts
import { Injectable, signal } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class NetworkService {
  online = signal<boolean>(navigator.onLine);

  constructor() {
    window.addEventListener('online', () => this.online.set(true));
    window.addEventListener('offline', () => this.online.set(false));
  }
}
```

`src/app/components/network-banner/network-banner.ts`

```ts
import { Component, inject } from '@angular/core';
import { NetworkService } from '../../core/network.service';

@Component({
  selector: 'app-network-banner',
  standalone: true,
  template: `
    @if (!net.online()) {
    <div class="net-banner" role="status">
      Hors-ligne : lecture possible en cache, envoi différé
    </div>
    }
  `,
  styles: [
    `
      .net-banner {
        background: #f7d7da;
        color: #7a1a22;
        padding: 0.5rem;
        text-align: center;
      }
    `,
  ],
})
export class NetworkBanner {
  net = inject(NetworkService);
}
```

Ajoute-le dans `app.html` en haut de page.

---

## 7) File d’attente **offline** (créations → sync en ligne)

Objectif : si l’utilisateur **crée une tâche hors-ligne**, on la **stocke** localement et on **rejoue** à la reconnexion.

> Simplifié : `localStorage`. En prod, préfère **IndexedDB** (ex: `idb-keyval`).

`src/app/core/offline-queue.service.ts`

```ts
import { Injectable, inject } from '@angular/core';
import { NetworkService } from './network.service';

type PendingCreate = { title: string; done: boolean; priority?: 'low' | 'med' | 'high' };

const KEY = 'taskflow.pendingCreates';

@Injectable({ providedIn: 'root' })
export class OfflineQueue {
  private net = inject(NetworkService);

  constructor() {
    window.addEventListener('online', () => this.flush());
  }

  enqueueCreate(t: PendingCreate) {
    const list = this.read();
    list.push(t);
    localStorage.setItem(KEY, JSON.stringify(list));
  }

  async flush() {
    if (!this.net.online()) return;
    const list = this.read();
    if (list.length === 0) return;
    try {
      // TODO: injecter TaskApi et envoyer réellement
      // Ici, on simule un flush réussi :
      localStorage.setItem(KEY, JSON.stringify([]));
    } catch {
      // Rester en attente
    }
  }

  private read(): PendingCreate[] {
    try {
      return JSON.parse(localStorage.getItem(KEY) ?? '[]');
    } catch {
      return [];
    }
  }
}
```

**Intégration dans le Store (module 5)** : si `!online`, au lieu d’appeler l’API :

```ts
// pseudo-code dans TaskStore.create(...)
if (!navigator.onLine) {
  // Optimistic UI local
  const optimistic = { id: Date.now(), ...payload };
  this.tasks.set([optimistic, ...this.tasks()]);
  // Enqueue pour flush à la reconnexion
  // inject(OfflineQueue).enqueueCreate(payload);
  return;
}
// Sinon appel API normal...
```

---

## 8) Tests & Lighthouse

### E2E : scénario **offline**

`e2e/pwa-offline.spec.ts`

```ts
import { test, expect } from '@playwright/test';

test('PWA offline: assets en cache + offline page', async ({ page, context }) => {
  await page.goto('/tasks');
  // Passe hors-ligne
  await context.setOffline(true);

  // Navigue vers une route déjà visitée : doit s’afficher grâce au SW
  await page.goto('/tasks');
  await expect(page.getByRole('heading', { name: /TaskFlow/i })).toBeVisible();

  // Navigue vers une nouvelle vue publique : fallback SPA via SW
  await page.goto('/formation'); // si SSR + pré-cachée, sinon SPA fallback
  await expect(page).toHaveTitle(/TaskFlow/);
});
```

### Lighthouse (Chrome DevTools)

Checklist PWA :

- **Installable** (manifest + icons + service worker)
- **Network resilient** (réponse offline)
- **Fast & Responsive** (déjà optimisé au module 8)

Cibles : **PWA ≥ 90**, **Performance ≥ 85**, **Best Practices ≥ 90**, **SEO ≥ 95**.

---

## 📝 Exercice noté

1. Ajoute la **bannière d’installation** (`InstallPrompt`) sur la landing et vérifie l’événement `beforeinstallprompt`.
2. Implémente l’**enqueue offline** pour `create()` (dans le Store), puis **flush** automatique lors de `online`.
3. Ajoute une page **/offline** et redirige l’utilisateur vers elle si l’app détecte `!online` au moment d’ouvrir une route **non en cache**.

**Barème (10 pts)**

- A2HS affiché & fonctionnel (3)
- Enqueue/flush offline (4)
- Page offline & redirection (3)

---

## ❓ Quiz (10 QCM/QR + corrigé)

1. Quel package active le SW Angular ? → `@angular/service-worker` via `ng add @angular/pwa` ✅
2. Où définit-on les stratégies de cache ? → `ngsw-config.json` ✅
3. “freshness” vs “performance” ? → **freshness = network-first**, **performance = cache-first** ✅
4. Le SW s’active en… → **build production** servi via HTTP ✅
5. Comment capter l’événement d’installation PWA ? → `beforeinstallprompt` ✅
6. Meilleur stockage pour file d’attente offline ? → **IndexedDB** (localStorage = démo) ✅
7. Fallback SPA pour navigations offline ? → `navigationUrls` dans `ngsw-config.json` ✅
8. Peut-on précacher les routes ? → Oui, via **prerender** + assets/app prefetch ✅
9. Comment afficher l’état réseau en Angular 20 ? → Signal piloté par `online/offline` ✅
10. Vrai/Faux : Le SW Angular gère nativement le **background sync**. → **Faux** (à faire soi-même ou via Workbox) ✅

---

## ♿ Accessibilité & UX

- Bannière réseau : **`role="status"`**, contrastes lisibles, focus visible.
- Bouton “Installer l’app” accessible au clavier, texte explicite.
- Page offline : instructions claires (aucune action bloquée).

---

## ✅ Critères de réussite

- App **installable** (icône sur l’écran d’accueil).
- **Lecture offline** des pages/ressources déjà visitées.
- **Créations** en offline **enregistrées** et **rejouées** à la reconnexion.
- Score Lighthouse **PWA ≥ 90**.

---

Tu veux qu’on enchaîne avec **/module 11 — Accessibilité & i18n** (WCAG AA, focus management, raccourcis clavier, i18n Angular avec FR/EN), ou directement **/module 12 — CI/CD & Déploiement (GitHub Actions + Vercel/Firebase)** pour clôturer la série ?
