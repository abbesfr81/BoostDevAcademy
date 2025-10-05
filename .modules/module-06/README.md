Génial, on muscle le niveau 💪
Voici **/module 6 — Signals & RxJS “pro”** (interop, state dérivé, effects, patterns de perf), prêt à coller dans `./modules/module-06/README.md`.

---

# 📘 Module 6 — Signals & RxJS “pro” (Interop, Derived State, Effects, Perf)

## 🎯 Objectifs SMART

- **Spécifique** : Maîtriser l’**interop Signals ↔ RxJS** avec `toSignal`, `toObservable`, `takeUntilDestroyed`.
- **Mesurable** : Implémenter **recherche débouncée**, **tri**, **pagination** et **selectors** dérivés, stables & performants.
- **Atteignable** : Snippets prêts à coller, basés sur TaskFlow.
- **Réaliste** : Patterns prod (optimistic UI, derived state, effects propres, cleanup).
- **Temporel** : 1 semaine (~8 h).

---

## 🗂 Plan de leçon (indicatif)

1. Quand utiliser **Signals** vs **RxJS** (cartographie)
2. **Interop** : `toSignal`, `toObservable`, `takeUntilDestroyed`
3. **Derived state** : `computed`, sélectionneurs (selectors)
4. Recherche **débouncée** + tri + pagination (perf & `track`)
5. **Effects** : side-effects propres + `onCleanup`
6. Micro-perf : éviter recalculs, clés stables, éviter effets “bruyants”

---

## 🧭 Signals vs RxJS — Guide rapide

| Cas                                                                                            | Privilégier                                        |
| ---------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| État d’UI local, simple (filtres, toggles, formulaire)                                         | **Signals** (`signal`, `computed`, `effect`)       |
| Flux utilisateur temporels (search input, drag, scroll), annulation, concurrence (`switchMap`) | **RxJS**                                           |
| Données réseau, WebSocket, polling, composition de flux                                        | **RxJS** + convertis le **résultat** en **Signal** |
| Dérivations synchrones (compter, filtrer en mémoire)                                           | **`computed`**                                     |
| Side-effects ciblés (persist URL, storage, télémétrie)                                         | **`effect`** + cleanup                             |

---

## ⚙️ Pré-requis (imports clés)

```ts
// Interop
import { toSignal, toObservable, takeUntilDestroyed } from '@angular/core/rxjs-interop';
// Signals
import { signal, computed, effect, ChangeDetectionStrategy } from '@angular/core';
// RxJS
import {
  debounceTime,
  distinctUntilChanged,
  combineLatest,
  map,
  startWith,
  switchMap,
  shareReplay,
} from 'rxjs';
```

> Pense à mettre tes composants en **OnPush** pour limiter le travail du change detector :
> `changeDetection: ChangeDetectionStrategy.OnPush`

---

## 1) Store enrichi : query débouncée, tri, pagination

On améliore le **TaskStore** (module 5) pour exposer des **sélecteurs** stables.

`src/app/core/task.store.ts` (extrait focalisé module 6)

```ts
import { Injectable, computed, signal } from '@angular/core';
import type { Task } from '../types';

@Injectable({ providedIn: 'root' })
export class TaskStore {
  // État source (déjà alimenté par API dans le module 5)
  tasks = signal<Task[]>([]);

  // UI state (signals)
  query = signal<string>('');
  sortBy = signal<'title' | 'priority' | 'done'>('title');
  pageIndex = signal<number>(0); // 0-based
  pageSize = signal<number>(10);

  // Derived selectors (synchro, performants)
  private filtered = computed(() => {
    const q = this.query().trim().toLowerCase();
    if (!q) return this.tasks();
    return this.tasks().filter((t) => t.title.toLowerCase().includes(q));
  });

  private sorted = computed(() => {
    const by = this.sortBy();
    const copy = [...this.filtered()];
    copy.sort((a, b) => {
      if (by === 'done') return Number(a.done) - Number(b.done);
      if (by === 'title') return a.title.localeCompare(b.title);
      // priority: low < med < high
      const rank = { low: 0, med: 1, high: 2 } as const;
      return rank[a.priority ?? 'med'] - rank[b.priority ?? 'med'];
    });
    return copy;
  });

  paged = computed(() => {
    const start = this.pageIndex() * this.pageSize();
    return this.sorted().slice(start, start + this.pageSize());
  });

  total = computed(() => this.filtered().length);
}
```

> **Règles d’or**
>
> - `computed` = pur, **sans side-effects**.
> - Ne fais pas d’`HTTP` ni `set()` dans un `computed`.
> - Utilise des **copie(s)** (`[...arr]`) pour trier sans muter l’état source.

---

## 2) Interop : query **débouncée** avec RxJS → Signal

On veut que `query` ne re-filtre qu’après un **pause** de frappe (UX). On va **écouter** la source RxJS (FormControl) et **pousser** dans `query` via `effect`.

### 2.1 Dans un composant de barre de recherche

`src/app/search/search.ts`

```ts
import { Component, ChangeDetectionStrategy, inject } from '@angular/core';
import { ReactiveFormsModule, FormControl } from '@angular/forms';
import { toSignal, toObservable } from '@angular/core/rxjs-interop';
import { debounceTime, distinctUntilChanged, startWith, map } from 'rxjs';
import { TaskStore } from '../core/task.store';

@Component({
  selector: 'app-search',
  standalone: true,
  imports: [ReactiveFormsModule],
  templateUrl: './search.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class Search {
  private store = inject(TaskStore);
  ctrl = new FormControl('', { nonNullable: true });

  // Stream debouncé → signal (lecture seule pour le template si besoin)
  value$ = this.ctrl.valueChanges.pipe(
    startWith(this.ctrl.value),
    debounceTime(250),
    distinctUntilChanged()
  );
  value = toSignal(this.value$, { initialValue: '' });

  // Pousser vers le store à chaque valeur debouncée
  constructor() {
    this.value$.subscribe((v) => this.store.query.set(v));
  }
}
```

`src/app/search/search.html`

```html
<input type="search" [formControl]="ctrl" placeholder="Rechercher une tâche…" />
```

> Alternative : garder la **source unique** (store) et ne refléter que via `router.queryParams` (module 3). Ici, on montre l’**interop clavier**.

---

## 3) Vue liste **pilotée par selectors**

`src/app/task-list/task-list.ts` (mise à jour perf)

```ts
import { Component, ChangeDetectionStrategy, inject } from '@angular/core';
import { TaskStore } from '../core/task.store';
import { TaskItem } from '../task-item/task-item';
import { Search } from '../search/search';

@Component({
  selector: 'app-task-list',
  standalone: true,
  imports: [TaskItem, Search],
  templateUrl: './task-list.html',
  styleUrls: ['./task-list.scss'],
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class TaskList {
  private store = inject(TaskStore);

  tasksPaged = this.store.paged;
  total = this.store.total;
  pageIndex = this.store.pageIndex;
  pageSize = this.store.pageSize;
  sortBy = this.store.sortBy;

  setSort(by: 'title' | 'priority' | 'done') {
    this.sortBy.set(by);
  }
  setPage(i: number) {
    this.pageIndex.set(i);
  }
}
```

`src/app/task-list/task-list.html` (extraits)

```html
<header class="toolbar">
  <app-search />
  <div class="sort">
    <button type="button" (click)="setSort('title')">Tri: Titre</button>
    <button type="button" (click)="setSort('priority')">Tri: Priorité</button>
    <button type="button" (click)="setSort('done')">Tri: Statut</button>
  </div>
</header>

<p aria-live="polite">Total : {{ total() }}</p>

@for (t of tasksPaged(); track t.id) {
<app-task-item [task]="t" (toggle)="/* déjà fait module 5 */" (remove)="/* idem */" />
}

<nav class="pager" aria-label="Pagination">
  @for (i of [].constructor(Math.ceil(total()/pageSize())); track i) {
  <button type="button" (click)="setPage(i)" [attr.aria-current]="pageIndex()===i ? 'page' : null">
    {{ i + 1 }}
  </button>
  }
</nav>
```

> Astuce perf : `track t.id` évite les re-créations de DOM.
> Pour la pager demo, on génère rapidement un tableau de taille `pages` — en vrai, crée un util simple.

---

## 4) Interop **Signals ↔ RxJS** pour données réseau “live”

Exemple : **auto-refresh** des tâches toutes les 60 s **uniquement** si l’onglet est visible.

`src/app/core/auto-refresh.ts`

```ts
import { Injectable, effect, inject, signal } from '@angular/core';
import { fromEvent, interval, map, startWith, switchMap, filter } from 'rxjs';
import { toSignal } from '@angular/core/rxjs-interop';
import { TaskStore } from './task.store';

@Injectable({ providedIn: 'root' })
export class AutoRefresh {
  private store = inject(TaskStore);

  private visible$ = fromEvent(document, 'visibilitychange').pipe(
    map(() => document.visibilityState === 'visible'),
    startWith(document.visibilityState === 'visible')
  );

  visible = toSignal(this.visible$, { initialValue: true });

  // Effect : si visible → tick toutes les 60s → reload
  constructor() {
    effect(() => {
      if (!this.visible()) return;
      const sub = interval(60000)
        .pipe(startWith(0))
        .subscribe(() => this.store['load']?.()); // appelle load() si exposé
      return () => sub.unsubscribe(); // cleanup quand visible() repasse false
    });
  }
}
```

> Ici on démontre un **effect** avec **cleanup**.
> Alternative : faire toute la logique en RxJS et ne garder qu’un `effect` minimal.

---

## 5) Patterns **effects** propres

```ts
import { effect } from '@angular/core';

// Pattern: side-effect avec nettoyage explicite
const stop = effect((onCleanup) => {
  // ... démarrer un interval/subscribe
  const id = setInterval(() => {
    /*...*/
  }, 1000);
  onCleanup(() => clearInterval(id));
});
```

**Anti-pattern** : déclencher des `set()` multiples en cascade dans un `effect` qui observe de nombreux signaux → **bruit** & boucles.
**Bonne pratique** : séparer état source (write), état dérivé (read-only via `computed`), side-effects **par responsabilité** (logger, storage, url, etc.).

---

## 6) Micro-perf & qualité

- Préfère **`computed`** aux recalculs manuels dans un `effect`.
- Clés stables dans `@for`.
- Découpe en **composants “purs”** (`OnPush`) recevant des signaux/inputs **immutables**.
- Évite de trier/filtrer dans le **template** ; fais-le dans des `computed`.
- Quand les listes deviennent **grosses**, off-load certains calculs côté Web Worker ou serveur (au module SSR/SEO).

---

## 📝 Exercice noté

**Sujet : Implémenter une “barre d’outils d’UX réactive”**

1. Ajoute un **toggle** `onlyUndone = signal(false)` ; crée un **selector** `visible = computed(...)` qui combine query/tri/onlyUndone/pagination.
2. Rends la **query** via `FormControl` **débouncée** (comme plus haut) **et** persiste-la dans l’URL (query param `q`), via un `effect` (module 3 + 6).
3. Ajoute un **auto-refresh** 60 s **uniquement si** l’utilisateur n’a pas tapé au clavier depuis 5 s (combine `fromEvent(document,'keydown')` + `debounceTime` + interop).

**Barème (10 pts)**

- Selector `visible` correct (3)
- Débouncing + persistance URL (4)
- Auto-refresh conditionnel (3)

---

## ❓ Quiz (10 QCM/QR + corrigé)

1. Quelle fonction convertit un **Observable** en **Signal** ?
   → `toSignal(obs$, { initialValue })` ✅
2. Et un **Signal** en **Observable** ?
   → `toObservable(signal)` ✅
3. Pour **annuler** automatiquement des subscriptions RxJS dans un composant ?
   → `takeUntilDestroyed()` ✅
4. Où écrire du **state dérivé** ?
   → Dans `computed(...)` ✅
5. Comment faire un **cleanup** dans un `effect` ?
   → Utiliser le callback `onCleanup` (1er arg du `effect`) ✅
6. Quelle stratégie CD recommander pour composants à signaux ?
   → `ChangeDetectionStrategy.OnPush` ✅
7. Quel opérateur RxJS est approprié pour **recherche** ?
   → `debounceTime` + `distinctUntilChanged` (+ `switchMap` côté HTTP) ✅
8. Quel opérateur pour **annuler** l’appel HTTP précédent si une nouvelle requête arrive ?
   → `switchMap` ✅
9. Où appliquer **tri/pagination** pour éviter des rerenders lourds ?
   → Dans des `computed`/sélecteurs du store ✅
10. Vrai/Faux : On peut déclencher un `this.store.load()` depuis un `computed`.
    → **Faux** (side-effect interdit dans `computed`) ✅

---

## ♿ Accessibilité & UX

- Annonce les changements de page/pagination via une zone `aria-live="polite"`.
- Les boutons de tri indiquent l’état (ex. `aria-pressed="true"`).
- Ne déclenche pas d’auto-refresh si le focus est dans un champ texte (préserve la saisie).

---

## ✅ Critères de réussite

- Query **débouncée** + tri + pagination **pilotent** la liste via **selectors**.
- Interop `toSignal`/`toObservable` utilisée proprement.
- Effects propres avec **cleanup** ; aucune boucle ou set intempestif.
- Exercice validé (toggle undone + persistance URL + auto-refresh conditionnel).

---

Tu veux que je te prépare le **/module 7 — Tests unitaires (Jest) & E2E (Playwright)** avec une **pyramide de tests** claire, setup Jest, tests de composants standalones (Signals), et un premier scénario E2E TaskFlow ?
