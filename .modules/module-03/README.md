Parfait, on continue !
Voici **/module 3 — Routing moderne & navigation** (Angular 20, standalone, lazy `loadComponent`, guards légers, query params, liens actifs), prêt à coller dans `./modules/module-03/README.md`.

---

# 📘 Module 3 — Routing moderne & Navigation (Angular 20)

## 🎯 Objectifs SMART

- **Spécifique** : Mettre en place un **routing standalone** avec **lazy loading** de composants.
- **Mesurable** : Accéder à `/tasks`, `/tasks/:id`, gérer **query params** (`?q=`), et un **guard** minimal.
- **Atteignable** : Snippets copiable/collable + pas-à-pas.
- **Réaliste** : Patterns utilisés en prod (route data, active link, preloading).
- **Temporel** : 1 semaine (~8 h).

---

## 🗂 Plan de leçon (indicatif)

1. Rappels du router standalone (20 min)
2. Définir `app.routes.ts` : pages & lazy load (60 min)
3. Paramètres d’URL & **query params** (60 min)
4. Guard léger (auth fake) + `canMatch` (60 min)
5. Liens actifs, navigation programmée, `route.data` (60 min)
6. Pré-chargement (preloading) & UX (40 min)

---

## 🧱 Structure cible des routes

- `/` → redirection vers `/tasks`
- `/tasks` → **TaskList** (lazy)
- `/tasks/:id` → **TaskDetails** (lazy)
- `/admin` → zone protégée par **guard** (ex : `AdminDashboard`, fake)

---

## 1) Définir les routes (standalone + lazy)

`src/app/app.routes.ts`

```ts
import { Routes, withPreloading, PreloadAllModules, provideRouter } from '@angular/router';

export const routes: Routes = [
  { path: '', pathMatch: 'full', redirectTo: 'tasks' },

  // Lazy load d'un composant standalone
  {
    path: 'tasks',
    loadComponent: () => import('./task-list/task-list').then((m) => m.TaskList),
    data: { title: 'Mes tâches' },
  },

  {
    path: 'tasks/:id',
    loadComponent: () => import('./task-details/task-details').then((m) => m.TaskDetails),
    data: { title: 'Détail tâche' },
  },

  {
    path: 'admin',
    loadComponent: () => import('./admin/admin-dashboard').then((m) => m.AdminDashboard),
    // Guard (ajouté plus bas)
    canMatch: [() => import('./auth/admin.guard').then((m) => m.canMatchAdmin)],
  },

  { path: '**', loadComponent: () => import('./not-found/not-found').then((m) => m.NotFound) },
];

// 👉 Dans main.ts, fournis le router avec preloading
// bootstrapApplication(App, { providers: [provideRouter(routes, withPreloading(PreloadAllModules))] })
```

> 💡 `loadComponent` charge un **composant standalone** sans `NgModule`.
> `data.title` servira à mettre à jour le `<title>` (SEO/UX) si besoin.

---

## 2) Liens & lien actif (dans `app.html`)

```html
<nav aria-label="Navigation principale">
  <a routerLink="/tasks" routerLinkActive="active" [routerLinkActiveOptions]="{ exact: true }"
    >Tâches</a
  >
  <a routerLink="/admin" routerLinkActive="active">Admin</a>
</nav>

<router-outlet />
```

`app.scss`

```scss
.active {
  font-weight: 600;
  text-decoration: underline;
}
```

---

## 3) Query params & navigation programmée (dans TaskList)

### Recherche `?q=`

Dans `task-list.html`, ajoutons une barre de recherche :

```html
<form class="search" (submit)="applyQuery(q.value); $event.preventDefault()">
  <input #q type="search" placeholder="Rechercher…" aria-label="Rechercher par titre" />
  <button type="submit">OK</button>
</form>
```

`task-list.ts`

```ts
import { Component, signal, computed, inject } from '@angular/core';
import { Router, ActivatedRoute } from '@angular/router';
import { TaskItem } from '../task-item/task-item';
import type { Task } from '../types';

@Component({
  selector: 'app-task-list',
  standalone: true,
  imports: [TaskItem],
  templateUrl: './task-list.html',
  styleUrls: ['./task-list.scss'],
})
export class TaskList {
  private router = inject(Router);
  private route = inject(ActivatedRoute);

  tasks = signal<Task[]>([
    { id: 1, title: 'Découvrir Angular 20', done: false },
    { id: 2, title: 'Composants & Templates', done: false },
    { id: 3, title: 'Routing moderne', done: false },
  ]);

  query = signal(''); // reflète ?q=
  filtered = computed(() => {
    const q = this.query().toLowerCase();
    if (!q) return this.tasks();
    return this.tasks().filter((t) => t.title.toLowerCase().includes(q));
  });

  constructor() {
    // Synchroniser query param → signal
    this.route.queryParamMap.subscribe((map) => this.query.set(map.get('q') ?? ''));
  }

  applyQuery(q: string) {
    this.router.navigate([], {
      relativeTo: this.route,
      queryParams: { q: q || null }, // null => retire le param
      queryParamsHandling: '',
    });
  }

  goToDetails(id: number) {
    this.router.navigate(['/tasks', id]);
  }
}
```

Dans la liste :

```html
<ul role="list">
  @for (t of filtered(); track t.id) {
  <li role="listitem">
    <button type="button" (click)="goToDetails(t.id)" aria-label="Voir le détail">
      {{ t.title }}
    </button>
  </li>
  }
</ul>
```

---

## 4) Page Détail `/tasks/:id` (lazy standalone)

`src/app/task-details/task-details.ts`

```ts
import { Component, computed, inject, signal } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';

type Task = { id: number; title: string; done: boolean };

@Component({
  selector: 'app-task-details',
  standalone: true,
  templateUrl: './task-details.html',
  styleUrls: ['./task-details.scss'],
})
export class TaskDetails {
  private route = inject(ActivatedRoute);
  private router = inject(Router);

  // Dans un vrai app, on récupérerait via service HTTP/Store.
  private mock = signal<Task[]>([
    { id: 1, title: 'Découvrir Angular 20', done: false },
    { id: 2, title: 'Composants & Templates', done: true },
    { id: 3, title: 'Routing moderne', done: false },
  ]);

  id = computed(() => Number(this.route.snapshot.paramMap.get('id')));
  task = computed(() => this.mock().find((t) => t.id === this.id()));

  backToList() {
    this.router.navigate(['/tasks']);
  }
}
```

`task-details.html`

```html
<section aria-labelledby="detail-title">
  @if (task()) {
  <h2 id="detail-title">Détail — {{ task()!.title }}</h2>
  <p><strong>ID :</strong> {{ task()!.id }}</p>
  <p><strong>Statut :</strong> @if (task()!.done) { Terminé } @else { En cours }</p>
  <button type="button" (click)="backToList()">← Retour aux tâches</button>
  } @else {
  <p role="status">Tâche introuvable.</p>
  <button type="button" (click)="backToList()">← Retour</button>
  }
</section>
```

---

## 5) Guard minimal avec `canMatch` (zone Admin)

`src/app/auth/admin.guard.ts`

```ts
import { inject } from '@angular/core';
import { CanMatchFn, Router, UrlSegment, Route } from '@angular/router';

// Fake auth (remplace par un vrai service plus tard)
let isAdmin = false;

export const canMatchAdmin: CanMatchFn = (route: Route, segments: UrlSegment[]) => {
  const router = inject(Router);
  if (isAdmin) return true;
  router.navigate(['/tasks'], { queryParams: { denied: 'admin' } });
  return false;
};
```

`src/app/admin/admin-dashboard.ts`

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-admin-dashboard',
  standalone: true,
  template: `
    <h2>Admin Dashboard</h2>
    <p>Zone réservée. Remplace le guard par une vraie auth plus tard.</p>
  `,
})
export class AdminDashboard {}
```

> 💡 `canMatch` empêche même le chargement du bundle si non autorisé (meilleur que `canActivate` pour lazy).

---

## 6) Mettre à jour le `<title>` via `route.data`

Option simple dans `app.ts` (root) :

```ts
import { Component, inject, effect } from '@angular/core';
import { Title } from '@angular/platform-browser';
import { Router, ActivatedRoute, NavigationEnd } from '@angular/router';
import { filter, map } from 'rxjs/operators';

@Component({
  selector: 'app-root',
  standalone: true,
  templateUrl: './app.html',
  styleUrls: ['./app.scss'],
})
export class App {
  private title = inject(Title);
  private router = inject(Router);
  private route = inject(ActivatedRoute);

  constructor() {
    this.router.events
      .pipe(
        filter((e) => e instanceof NavigationEnd),
        map(() => {
          let r = this.route;
          while (r.firstChild) r = r.firstChild;
          return r.snapshot.data?.['title'] as string | undefined;
        })
      )
      .subscribe((t) => {
        this.title.setTitle(t ? `TaskFlow — ${t}` : 'TaskFlow');
      });
  }
}
```

---

## 📝 Exercice noté

**Sujet :**

- Crée une page **NotFound** (lazy `not-found`) et route `**`.
- Ajoute une page **About** (`/about`) avec `data: { title: 'À propos' }`.
- Dans `TaskList`, si `?denied=admin`, affiche un message d’alerte non intrusif.
- Ajoute un **lien actif** vers `/about` dans `app.html`.

**Barème (10 pts)**

- NotFound lazy opérationnel (3)
- About + `data.title` fonctionnel (3)
- Gestion `?denied=admin` (2)
- Lien actif & a11y nav (2)

---

## ❓ Quiz (10 QCM/QR + corrigé)

1. Quelle API charge un **composant standalone** paresseusement ?
   → `loadComponent: () => import('...').then(m => m.Comp)` ✅
2. À quoi sert `canMatch` vs `canActivate` ?
   → Empêche le **matching** et le **chargement** si non autorisé ✅
3. Où placer le titre de page associé à une route ?
   → Dans `route.data.title` ✅
4. Comment lire un **paramètre de route** `:id` ?
   → `route.snapshot.paramMap.get('id')` (ou via `paramMap` observable) ✅
5. Comment **mettre à jour** les query params sans recharger la page ?
   → `router.navigate([], { queryParams: {...}, relativeTo: route })` ✅
6. Comment marquer un lien actif dans le template ?
   → `routerLinkActive="active"` (+ options) ✅
7. Quelle option de router précharge tous les modules ?
   → `withPreloading(PreloadAllModules)` ✅
8. Pourquoi utiliser `track` avec `@for` ?
   → Pour des itérations performantes et stables ✅
9. Quelle méthode pour naviguer par code vers `/tasks/3` ?
   → `router.navigate(['/tasks', 3])` ✅
10. Vrai/Faux : Avec `loadComponent`, on a encore besoin d’un `NgModule`.
    → **Faux** ✅

---

## ♿ Accessibilité & SEO (rappel)

- `<nav>` avec `aria-label`, liens **focusables** et visibles au clavier.
- Messages d’état (`role="status"`, `aria-live="polite"`) pour recherches/erreurs.
- Titres cohérents par page (et `Title` mis à jour).
- Routes publiques **SSR/SEO** prêtes pour le module 9.

---

## ✅ Critères de réussite

- Navigation `/tasks` ↔ `/tasks/:id` OK.
- Query params `?q=` synchronisés ↔ UI.
- Guard `canMatch` fonctionnel sur `/admin`.
- Lien actif et NotFound en place.

---

Tu veux qu’on enchaîne avec **/module 4 — Formulaires & Validation** (Reactive Forms, validators custom, `ControlValueAccessor` light, UX & a11y des erreurs, et intégration directe avec TaskFlow) ?
