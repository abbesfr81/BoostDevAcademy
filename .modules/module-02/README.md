Parfait, on enchaîne 👇
Voici **/module 2 — Composants & Templates (TaskList & TaskItem)** au format Angular 20 (naming moderne, `@if/@for`, **signals inputs/outputs**). À coller dans `./modules/module-02/README.md`.

---

# 📘 Module 2 — Composants & Templates (TaskList & TaskItem)

## 🎯 Objectifs SMART

- **Spécifique** : Structurer l’UI en **deux composants standalone** : `task-list` (parent) et `task-item` (enfant).
- **Mesurable** : Afficher une liste de tâches avec `@for`, gérer la sélection/suppression via **outputs signalés**.
- **Atteignable** : Pas-à-pas reproductible et snippets copiable/collable.
- **Réaliste** : Utilise **inputs/outputs basés sur signals** (API moderne Angular 20).
- **Temporel** : 1 semaine (~8 h).

---

## 🗂 Plan de leçon (minutage indicatif)

1. Rappel Standalone + nouveau control flow (20 min)
2. Conception parent/enfant (schéma de données) (30 min)
3. Génération composants & arborescence (20 min)
4. **Inputs signals** (`input()`), **Outputs signals** (`output()`) (80 min)
5. Template avancé `@for` + `track` + slots d’actions (60 min)
6. Petites interactions : toggle, delete (50 min)
7. A11y (roles, labels) & style SCSS (40 min)

---

## 🧠 Modèle de donnée (simple)

```ts
export type Task = {
  id: number;
  title: string;
  done: boolean;
};
```

---

## 🖥️ Démo guidée (pas-à-pas)

### 1) Générer les composants

```bash
# Dans le dossier du projet
ng g c task-list --standalone
ng g c task-item --standalone
```

### 2) `src/app/task-item/task-item.ts`

- **But** : afficher 1 tâche + émettre des actions (toggle/del) au parent.
- **Angular 20 moderne** : `input()` et `output()` (signals) au lieu de `@Input/@Output`.

```ts
import { Component, input, output } from '@angular/core';
import type { Task } from '../types';

@Component({
  selector: 'app-task-item',
  standalone: true,
  templateUrl: './task-item.html',
  styleUrls: ['./task-item.scss'],
})
export class TaskItem {
  // ✅ Inputs/Outputs basés sur signals (Angular 20)
  task = input.required<Task>();
  toggle = output<number>(); // émet l'id de la tâche
  remove = output<number>();

  onToggle() {
    this.toggle.emit(this.task().id);
  }

  onRemove() {
    this.remove.emit(this.task().id);
  }
}
```

`src/app/task-item/task-item.html`

```html
<li class="task-item" [class.done]="task().done" role="listitem" aria-label="Tâche">
  <label class="task-checkbox">
    <input
      type="checkbox"
      [checked]="task().done"
      (change)="onToggle()"
      aria-label="Marquer la tâche comme terminée"
    />
    <span class="title">{{ task().title }}</span>
  </label>

  <button type="button" (click)="onRemove()" aria-label="Supprimer la tâche">✕</button>
</li>
```

`src/app/task-item/task-item.scss`

```scss
.task-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.5rem 0.75rem;
  border-bottom: 1px solid #eee;

  &.done .title {
    text-decoration: line-through;
    opacity: 0.65;
  }

  .task-checkbox {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    flex: 1;
  }

  button {
    border: none;
    background: transparent;
    font-size: 1rem;
    cursor: pointer;
  }
}
```

---

### 3) `src/app/task-list/task-list.ts`

- **But** : stocker la liste (signal), rendre `@for`, relayer les actions.
- Démonstration de **computed** et **update**.

```ts
import { Component, signal, computed } from '@angular/core';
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
  tasks = signal<Task[]>([
    { id: 1, title: 'Découvrir Angular 20', done: false },
    { id: 2, title: 'Créer TaskList/TaskItem', done: false },
    { id: 3, title: 'Brancher inputs/outputs (signals)', done: false },
  ]);

  nextId = 4;

  remaining = computed(() => this.tasks().filter((t) => !t.done).length);

  add(title: string) {
    const trimmed = title.trim();
    if (!trimmed) return;
    const t: Task = { id: this.nextId++, title: trimmed, done: false };
    this.tasks.update((list) => [t, ...list]);
  }

  toggle(id: number) {
    this.tasks.update((list) => list.map((t) => (t.id === id ? { ...t, done: !t.done } : t)));
  }

  remove(id: number) {
    this.tasks.update((list) => list.filter((t) => t.id !== id));
  }

  clearDone() {
    this.tasks.update((list) => list.filter((t) => !t.done));
  }
}
```

`src/app/task-list/task-list.html`

```html
<section aria-labelledby="tasks-title">
  <header class="header">
    <h2 id="tasks-title">Mes tâches</h2>
    <p aria-live="polite">Restantes : {{ remaining() }}</p>
    <form (submit)="add(input.value); input.value=''; $event.preventDefault()">
      <input #input type="text" placeholder="Ajouter une tâche…" aria-label="Nouvelle tâche" />
      <button type="submit">Ajouter</button>
    </form>
  </header>

  @if (tasks().length === 0) {
  <p role="status">Aucune tâche pour l’instant.</p>
  } @else {
  <ul role="list" class="list">
    @for (t of tasks(); track t.id) {
    <app-task-item [task]="t" (toggle)="toggle($event)" (remove)="remove($event)" />
    }
  </ul>

  <footer class="footer">
    <button type="button" (click)="clearDone()">Supprimer les terminées</button>
  </footer>
  }
</section>
```

`src/app/task-list/task-list.scss`

```scss
.header {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 0.75rem;
  align-items: center;

  form {
    grid-column: 1 / -1;
    display: flex;
    gap: 0.5rem;

    input {
      flex: 1;
      padding: 0.5rem 0.75rem;
      border: 1px solid #ddd;
      border-radius: 0.5rem;
    }
    button {
      padding: 0.5rem 0.75rem;
      border-radius: 0.5rem;
    }
  }
}

.list {
  margin: 0.75rem 0;
  padding: 0;
  list-style: none;
}

.footer {
  display: flex;
  justify-content: flex-end;
}
```

---

### 4) Intégration dans `app.html`

```html
<h1>TaskFlow</h1>
<app-task-list></app-task-list>
```

> Si tu as un routing dédié, ajoute une entrée dans `app.routes.ts` avec `loadComponent: () => import('./task-list/task-list').then(m => m.TaskList)`.

---

## 📝 Exercice noté

**Sujet :**
Ajoute un **filtre d’affichage** dans `task-list` : `Tous | Actifs | Terminés`.

- Utilise un **signal** `filter = signal<'all'|'active'|'done'>('all')`.
- Calcule une liste dérivée `visibleTasks = computed(...)` en fonction du filtre.
- Adapte le `@for` pour rendre `visibleTasks()`.
- Style simple pour indiquer le filtre actif.

**Barème (10 pts)**

- Signal `filter` (2)
- `computed visibleTasks` (3)
- Intégration `@for` + track (3)
- Styles/a11y basiques (2)

---

## ❓ Quiz (10 QCM/QR + corrigé)

1. Comment déclarer un **input** basé signal dans Angular 20 ?
   → `myProp = input<Type>()` (ou `input.required<Type>()`) ✅
2. Comment déclarer un **output** basé signal ?
   → `myEvent = output<PayloadType>()` ✅
3. Dans un template, comment afficher une liste performante ?
   → `@for (item of items(); track item.id) { ... }` ✅
4. Quelle méthode utilises-tu pour **mettre à jour** un `signal` avec l’état précédent ?
   → `.update(prev => ...)` ✅
5. À quoi sert `computed(...)` ?
   → Créer une **valeur dérivée** recalculée automatiquement ✅
6. Quel rôle ARIA indiquer pour une liste de tâches ?
   → `role="list"` et `role="listitem"` pour chaque item ✅
7. Comment éviter les re-créations lourdes côté template ?
   → Utiliser `track` dans `@for` (clé stable) ✅
8. Comment émettre l’ID d’une tâche à supprimer depuis l’enfant ?
   → `remove.emit(task().id)` ✅
9. Où placer la logique métier (toggle/remove) ?
   → Dans le **parent** `TaskList` (et/ou service dédié) ✅
10. Vrai/Faux : `output()` remplace `EventEmitter` classique.
    → **Vrai** dans l’API moderne basée signals ✅

---

## 📦 Snippets utiles

**Types partagés (`src/app/types.ts`)**

```ts
export type Task = { id: number; title: string; done: boolean };
```

**Route paresseuse vers TaskList (`app.routes.ts`)**

```ts
import { Routes } from '@angular/router';

export const routes: Routes = [
  { path: '', redirectTo: 'tasks', pathMatch: 'full' },
  {
    path: 'tasks',
    loadComponent: () => import('./task-list/task-list').then((m) => m.TaskList),
  },
];
```

**Filtre (extrait à coller dans `TaskList`)**

```ts
filter = signal<'all' | 'active' | 'done'>('all');

visibleTasks = computed(() => {
  const f = this.filter();
  const list = this.tasks();
  if (f === 'active') return list.filter((t) => !t.done);
  if (f === 'done') return list.filter((t) => t.done);
  return list;
});
```

```html
<!-- Boutons de filtre dans header -->
<nav class="filters" aria-label="Filtrer les tâches">
  <button type="button" (click)="filter.set('all')" [attr.aria-pressed]="filter() === 'all'">
    Tous
  </button>
  <button type="button" (click)="filter.set('active')" [attr.aria-pressed]="filter() === 'active'">
    Actifs
  </button>
  <button type="button" (click)="filter.set('done')" [attr.aria-pressed]="filter() === 'done'">
    Terminés
  </button>
</nav>

<!-- remplacer tasks() par visibleTasks() dans le @for -->
@for (t of visibleTasks(); track t.id) { ... }
```

---

## ♿ Accessibilité & SEO (rappel)

- `role="list"` / `role="listitem"` + `aria-live` sur les messages d’état.
- Boutons de filtre avec `aria-pressed` (toggle state).
- Titres hiérarchisés : `h1` (app) → `h2` (section).
- Titres de page cohérents (`<title>TaskFlow — Mes tâches</title>`).

---

## ✅ Critères de réussite

- Liste rendue avec `@for` + `track`.
- Communication enfant → parent via `output()` moderne.
- Statut “Restantes : {{ remaining() }}” exact.
- Exercice de **filtre** implémenté et fonctionnel.

---

Tu veux qu’on passe au **/module 3 — Routing moderne & navigation** (lazy loading de composants standalone, guards légers, params & query params, liens actifs, etc.) ?
