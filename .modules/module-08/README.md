Parfait, on verrouille la perf avant SSR/SEO 👇
Voici **/module 8 — Optimisation & Patterns (Change Detection, perf, micro-patterns, option NgRx)**, prêt à coller dans `./modules/module-08/README.md`.

---

# 📘 Module 8 — Optimisation & Patterns (Angular 20)

## 🎯 Objectifs SMART

- **Spécifique** : Réduire le coût de rendu via **OnPush**, `@for(track ...)`, `computed`, `@defer`, virtual scroll CDK.
- **Mesurable** : LCP ≤ **2,5 s** (local), **CLS ≈ 0**, > **60 fps** lors du scroll long.
- **Atteignable** : Snippets copiable/collable, check-list claire.
- **Réaliste** : Patterns prod (container/presentational, lazy, budgets).
- **Temporel** : 1 semaine (~8 h).

---

## 🗂 Plan de leçon (indicatif)

1. **ChangeDetection** : `OnPush` + signaux (30 min)
2. **Listes performantes** : `@for(track)`, pagination, **CDK Virtual Scroll** (90 min)
3. **Lazy UI** : `@defer` (+ placeholder/loading/error, triggers) (60 min)
4. **Container/Presentational** + “pure components” (40 min)
5. **Budgets & analyse** : budgets `angular.json`, `source-map-explorer` (40 min)
6. **Micro-optimisations** : images, event handlers, mémos (40 min)
7. (**Option**) aperçu **NgRx Signals** pour états complexes (40 min)

---

## 1) Change Detection “propre” (OnPush + Signals)

> Les signaux notifient finement → **OnPush** = par défaut.

Exemple (mise à jour sur `TaskList`, `TaskItem`, etc.) :

```ts
import { Component, ChangeDetectionStrategy } from '@angular/core';

@Component({
  // ...
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class TaskList {}
```

**Règles d’or :**

- Éviter les objets recréés à chaque rendu (préférer immutabilité + `computed`).
- Ne fais **aucun** traitement lourd dans le template : calcule-le en `computed`.

---

## 2) Listes performantes : `@for(track ...)` + Virtual Scroll

### 2.1 `@for` (déjà utilisé)

```html
@for (t of tasksPaged(); track t.id) {
<app-task-item [task]="t" (toggle)="toggle($event)" (remove)="remove($event)" />
}
```

- **Toujours** fournir une clé stable (`track t.id`).
- Pré-filtrer/tri/pager via **selectors** (module 6), pas dans le template.

### 2.2 **CDK Virtual Scroll** (pour 2k+ items)

> Oui, `cdkVirtualFor` garde la syntaxe `*`, c’est normal.

```bash
npm i @angular/cdk
```

`task-list.ts`

```ts
import { ScrollingModule } from '@angular/cdk/scrolling';
import { Component, ChangeDetectionStrategy } from '@angular/core';
import { TaskItem } from '../task-item/task-item';

@Component({
  selector: 'app-task-list',
  standalone: true,
  imports: [ScrollingModule, TaskItem],
  templateUrl: './task-list.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class TaskList {
  /* conserve tes signals & selectors */
}
```

`task-list.html`

```html
<cdk-virtual-scroll-viewport itemSize="56" class="viewport" role="list">
  <div *cdkVirtualFor="let t of tasks(); trackBy: trackId" role="listitem">
    <app-task-item [task]="t" (toggle)="toggle(t.id)" (remove)="remove(t.id)" />
  </div>
</cdk-virtual-scroll-viewport>
```

`task-list.ts` (méthode de tracking)

```ts
trackId = (_: number, t: { id: number }) => t.id;
```

`task-list.scss`

```scss
.viewport {
  height: 70vh;
  width: 100%;
}
```

> Utilise **Virtual Scroll** uniquement au-delà d’un certain volume (sinon pagination simple = plus lisible).

---

## 3) Lazy UI avec `@defer`

> Différer le rendu ou le chargement d’un **sous-arbre lourd** (charts, analytics, help pane, etc.).

```html
<!-- Dans app.html ou une page -->
@defer (on viewport) {
<app-analytics-panel />
} @placeholder {
<p>Chargement des statistiques…</p>
} @loading {
<p>Préparation…</p>
} @error {
<p>Impossible de charger le panneau.</p>
}
```

**Triggers utiles** :

- `on viewport` (quand visible)
- `on interaction` (click/hover d’un bouton)
- `on idle` (quand le thread est libre)
- `when someSignal()` (quand une condition est vraie)

---

## 4) Pattern **Container / Presentational**

- **Container** : lit/écrit le **store** (signals), fait les appels (TaskList).
- **Presentational** : reçoit des **inputs** (via `input()`) et émet des **outputs** (`output()`), sans dépendance au store (TaskItem, TaskForm, PriorityToggle).
- Avantages : **re-rendus localisés**, composants testables, SSR-friendly.

---

## 5) Budgets & analyse de bundle

### 5.1 Budgets (`angular.json`)

```json
{
  "projects": {
    "taskflow": {
      "architect": {
        "build": {
          "configurations": {
            "production": {
              "budgets": [
                { "type": "initial", "maximumWarning": "250kb", "maximumError": "300kb" },
                { "type": "anyComponentStyle", "maximumWarning": "6kb", "maximumError": "10kb" }
              ]
            }
          }
        }
      }
    }
  }
}
```

### 5.2 Analyse bundle

```bash
npm i -D source-map-explorer
npm run build -- --configuration production --source-map
npx source-map-explorer dist/taskflow/browser/*.js
```

> Identifie les dépendances lourdes → **lazy** ciblé, alternatives plus légères.

---

## 6) Micro-optimisations utiles

- **Images** : `loading="lazy"`, `decoding="async"`, `width/height` explicites (évite **CLS**).
- **Événements** fréquents (scroll/resize) : `passive` listeners (dans directives), throttling (RxJS `auditTime`).
- **Mémos** : valeurs calculées → `computed`.
- **SCSS** : évite les sélecteurs ultra-profonds, privilégie des classes plates (moins de recalcul).
- **Éviter** les closures recréées dans le template (préférer méthodes/handlers stables si nécessaire).
- **Pré-rendu conditionnel** via `@defer` plutôt que `@if` si le coût de **chargement** est important (gros modules).

---

## 7) (Option) États complexes : **NgRx Signals**

> Utile si tu as **plusieurs domaines**, effets transverses, undo/redo, etc.

Blueprint ultra-léger :

```ts
// npm i @ngrx/signals @ngrx/store
import { signalStore, withState, withMethods, withComputed } from '@ngrx/signals';

type TaskState = { tasks: Task[] };

export const TaskSignalStore = signalStore(
  { providedIn: 'root' },
  withState<TaskState>({ tasks: [] }),
  withComputed(({ tasks }) => ({
    remaining: () => tasks().filter((t) => !t.done).length,
  })),
  withMethods((store) => ({
    setAll(list: Task[]) {
      store.tasks.set(list);
    },
    toggle(id: number) {
      store.tasks.update((list) => list.map((t) => (t.id === id ? { ...t, done: !t.done } : t)));
    },
  }))
);
```

> Combine bien avec **effects** pour HTTP/side-effects. Ne l’ajoute que si la complexité le justifie.

---

## 📝 Exercice noté

1. Remplace la liste classique par **CDK Virtual Scroll** quand `tasks().length > 1000` (sinon liste paginée).
2. Ajoute un panneau “**Stats**” (total, done, remaining, top mots-clés) rendu via `@defer (on interaction)` (bouton “Voir les stats”).
3. Mets en place des **budgets** et fais un **rapport** de bundle (copie un screenshot/texte de `source-map-explorer` dans `./docs/perf-report.md`).

**Barème (10 pts)**

- Virtual Scroll conditionnel (4)
- `@defer` + UX placeholder/loading/error (4)
- Budgets + rapport de bundle (2)

---

## ❓ Quiz (10 QCM/QR + corrigé)

1. Quelle stratégie de CD recommander avec des signaux ? → **OnPush** ✅
2. Pourquoi `track t.id` dans `@for` ? → Clé stable, évite re-créations DOM ✅
3. `@defer (on idle)` sert à… → Charger/rendre quand le thread est libre ✅
4. Quand utiliser CDK Virtual Scroll ? → Listes très longues (2k+ items) ✅
5. Où placer tri/filtre/pagination ? → Dans **computed/selectors**, pas le template ✅
6. Un **placeholder** `@defer` s’affiche… → Avant que le bloc différé soit prêt ✅
7. Un budget “anyComponentStyle” limite… → La taille des **styles** d’un composant ✅
8. Quelle lib pour analyser un bundle localement ? → `source-map-explorer` ✅
9. Pourquoi container/presentational ? → Re-rendus localisés + testabilité ✅
10. Vrai/Faux : `cdkVirtualFor` remplace `@for`. → **Faux**, c’est un autre mécanisme de rendu ✅

---

## ♿ Accessibilité & UX

- Placeholder/loading/error de `@defer` doivent être **navigables** et annoncer l’état (`role="status"`/`aria-live`).
- Virtual Scroll : garder **la hauteur** de viewport stable (évite sauts).
- Focus visible sur tous les contrôles (même dans les zones différées).

---

## ✅ Critères de réussite

- OnPush partout ; aucune logique lourde dans templates.
- LCP ↓, scroll fluide, CLS ≈ 0.
- `@defer` utilisé intelligemment (pas partout).
- Budgets actifs + rapport bundle partagé.

---

Tu veux que je lance le **/module 9 — SSR & SEO** (Angular Universal, Hydration, meta/OG, `schema.org/Course`, sitemap/robots, perf perçue) pour préparer ton site à ranker et charger vite ?
