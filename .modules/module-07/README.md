Parfait, on passe au **/module 7 — Tests unitaires (Jest) & E2E (Playwright)**. Tu peux coller tel quel dans `./modules/module-07/README.md`.
(Angular 20, standalone, **signals**, nouveau control flow, naming moderne.)

---

# 📘 Module 7 — Tests unitaires (Jest) & E2E (Playwright)

## 🎯 Objectifs SMART

- **Spécifique** : Mettre en place **Jest** pour les tests unitaires et **Playwright** pour les tests E2E.
- **Mesurable** : Couverture minimale 80 % sur le cœur (TaskItem, TaskList, TaskStore, validators), 1 scénario E2E “Add → Filter → Toggle → Delete”.
- **Atteignable** : Setup outillé + snippets prêts.
- **Réaliste** : Mocks HTTP, tests de **signals**, sélecteurs accessibles, CI-ready.
- **Temporel** : 1 semaine (~8 h).

---

## 🗂 Plan de leçon

1. Installer & configurer **Jest** (Angular 20 + `jest-preset-angular`)
2. Écrire des **tests de composants standalone** (events, DOM, control flow)
3. Tester un **Store à signals** (mocks d’API, optimistic UI)
4. Tester des **validators** (sync & async)
5. Installer & configurer **Playwright** (dev server + baseURL)
6. Écrire un **scénario E2E** stable (data-testid, rôles)

---

## 1) Setup **Jest** (Angular 20)

```bash
npm i -D jest jest-preset-angular @types/jest
```

`jest.config.ts` (racine)

```ts
import type { Config } from 'jest';

const config: Config = {
  preset: 'jest-preset-angular',
  testEnvironment: 'jsdom',
  setupFilesAfterEnv: ['<rootDir>/setup-jest.ts'],
  transform: {
    '^.+\\.(ts|mjs|js|html)$': 'jest-preset-angular',
  },
  moduleFileExtensions: ['ts', 'html', 'js'],
  testMatch: ['**/?(*.)+(spec).ts'],
  collectCoverageFrom: ['src/app/**/*.{ts,html}', '!src/main.ts', '!src/app/**/index.ts'],
  coverageThreshold: {
    global: { lines: 80, statements: 80, functions: 80, branches: 70 },
  },
};
export default config;
```

`setup-jest.ts` (racine)

```ts
import 'jest-preset-angular/setup-jest';
```

Scripts `package.json`

```json
{
  "scripts": {
    "test": "jest --passWithNoTests",
    "test:watch": "jest --watch",
    "test:ci": "jest --ci --reporters=default --reporters=jest-junit"
  }
}
```

> Angular 20 + standalone : on teste via **TestBed** en important directement le composant (pas de `NgModule`).

---

## 2) Tests **composant standalone** — `TaskItem`

Ajoute des **data-testid** pour E2E/UT stables.

`src/app/task-item/task-item.html` (ajouts)

```html
<li class="task-item" [class.done]="task().done" role="listitem" data-testid="task-item">
  <label class="task-checkbox">
    <input
      data-testid="task-done"
      type="checkbox"
      [checked]="task().done"
      (change)="onToggle()"
      aria-label="Marquer la tâche comme terminée"
    />
    <span class="title" data-testid="task-title">{{ task().title }}</span>
  </label>

  <button
    type="button"
    data-testid="task-remove"
    (click)="onRemove()"
    aria-label="Supprimer la tâche"
  >
    ✕
  </button>
</li>
```

`src/app/task-item/task-item.spec.ts`

```ts
import { TestBed } from '@angular/core/testing';
import { By } from '@angular/platform-browser';
import { TaskItem } from './task-item';

describe('TaskItem (standalone)', () => {
  it('émet toggle et remove avec l’ID', () => {
    const fixture = TestBed.configureTestingModule({
      imports: [TaskItem],
    }).createComponent(TaskItem);
    const comp = fixture.componentInstance;

    comp.task.set({ id: 1, title: 'Test', done: false });
    const toggled: number[] = [];
    const removed: number[] = [];
    comp.toggle.subscribe((v) => toggled.push(v));
    comp.remove.subscribe((v) => removed.push(v));

    fixture.detectChanges();

    // toggle
    const checkbox = fixture.debugElement.query(By.css('[data-testid="task-done"]'))
      .nativeElement as HTMLInputElement;
    checkbox.click();
    fixture.detectChanges();

    // remove
    const btnRemove = fixture.debugElement.query(By.css('[data-testid="task-remove"]'))
      .nativeElement as HTMLButtonElement;
    btnRemove.click();
    fixture.detectChanges();

    expect(toggled).toEqual([1]);
    expect(removed).toEqual([1]);
  });
});
```

---

## 3) Tests **TaskStore** (signals + optimistic UI)

Mocke l’API via **providers override**.

`src/app/core/task.store.spec.ts`

```ts
import { TestBed } from '@angular/core/testing';
import { of, throwError } from 'rxjs';
import { TaskStore } from './task.store';
import { TaskApi } from './task-api';
import type { Task } from '../types';

describe('TaskStore', () => {
  let store: TaskStore;
  let api: jest.Mocked<TaskApi>;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        TaskStore,
        {
          provide: TaskApi,
          useValue: {
            list: jest.fn(),
            create: jest.fn(),
            update: jest.fn(),
            remove: jest.fn(),
          },
        },
      ],
    });
    store = TestBed.inject(TaskStore);
    api = TestBed.inject(TaskApi) as any;
  });

  it('load() nourrit tasks et reset error', () => {
    const data: Task[] = [{ id: 1, title: 'A', done: false }];
    api.list.mockReturnValue(of(data));
    store.load();
    expect(store.tasks()).toEqual(data);
    expect(store.error()).toBeNull();
    expect(store.loading()).toBe(false);
  });

  it('create() => optimistic + rollback si API échoue', () => {
    store.tasks.set([]);
    api.create.mockReturnValue(throwError(() => new Error('fail')));
    store.create({ title: 'X', done: false });
    // Optimistic d’abord
    expect(store.tasks().length).toBe(1);
    // Après l’échec → rollback (async microtask)
    // Force une micro-tick
    return Promise.resolve().then(() => {
      expect(store.tasks().length).toBe(0);
      expect(store.error()).toBeTruthy();
    });
  });

  it('toggle() met à jour done et rollback si échec', () => {
    store.tasks.set([{ id: 1, title: 'A', done: false }]);
    api.update.mockReturnValue(throwError(() => new Error('fail')));
    store.toggle(1);
    expect(store.tasks()[0].done).toBe(true);
    return Promise.resolve().then(() => {
      expect(store.tasks()[0].done).toBe(false); // rollback
    });
  });
});
```

---

## 4) Tests **validators** (sync & async)

Extrait du module 4 (ex: `titleMinWords` + `titleUnavailableAsync`).

`src/app/task-form/validators.spec.ts`

```ts
import { AbstractControl, FormControl } from '@angular/forms';
import { firstValueFrom } from 'rxjs';

// Copie minimale des validateurs utilisés dans le module 4 :
function titleMinWords(min = 2) {
  return (control: AbstractControl) => {
    const value = String(control.value ?? '').trim();
    const words = value.split(/\s+/).filter(Boolean);
    return words.length >= min ? null : { minWords: { required: min, actual: words.length } };
  };
}
function titleUnavailableAsync(usedTitles: () => string[]) {
  return (control: AbstractControl) =>
    new Promise((resolve) => {
      const taken = usedTitles().includes(String(control.value ?? '').trim());
      setTimeout(() => resolve(taken ? { titleTaken: true } : null), 10);
    });
}

describe('Validators', () => {
  it('titleMinWords - OK si >= 2', () => {
    const ctrl = new FormControl('Ecrire doc');
    expect(titleMinWords(2)(ctrl as any)).toBeNull();
  });

  it('titleMinWords - KO si < 2', () => {
    const ctrl = new FormControl('Un');
    const err = titleMinWords(2)(ctrl as any);
    expect(err).toBeTruthy();
    expect((err as any).minWords.required).toBe(2);
  });

  it('titleUnavailableAsync - KO si déjà utilisé', async () => {
    const ctrl = new FormControl('Tâche A');
    const err = await titleUnavailableAsync(() => ['Tâche A'])(ctrl as any);
    expect(err).toEqual({ titleTaken: true });
  });
});
```

---

## 5) Setup **Playwright** (E2E)

```bash
npm i -D @playwright/test
npx playwright install
```

`playwright.config.ts` (racine)

```ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',
  timeout: 60_000,
  use: {
    baseURL: 'http://localhost:4200',
    trace: 'retain-on-failure',
  },
  webServer: {
    command: 'npm run start',
    port: 4200,
    timeout: 120_000,
    reuseExistingServer: true,
  },
  projects: [{ name: 'chromium', use: { ...devices['Desktop Chrome'] } }],
});
```

Script `package.json`

```json
{ "scripts": { "e2e": "playwright test" } }
```

---

## 6) Scénario **E2E** TaskFlow

Prépare quelques **data-testid** supplémentaires côté `task-list.html` :

```html
<form class="search" (submit)="applyQuery(q.value); $event.preventDefault()">
  <input #q type="search" data-testid="search-input" placeholder="Rechercher…" />
  <button type="submit" data-testid="search-submit">OK</button>
</form>
```

`e2e/taskflow.spec.ts`

```ts
import { test, expect } from '@playwright/test';

test('Add → Filter → Toggle → Delete', async ({ page }) => {
  await page.goto('/tasks');

  // Ajout via TaskForm
  await page.getByLabel('Titre').fill('Écrire la doc Angular');
  await page.getByRole('button', { name: 'Enregistrer' }).click();

  // La tâche apparaît
  const firstItem = page.getByTestId('task-item').first();
  await expect(firstItem).toContainText('Écrire la doc Angular');

  // Filtrer
  await page.getByTestId('search-input').fill('doc');
  await page.getByTestId('search-submit').click();
  await expect(firstItem).toContainText('Écrire la doc Angular');

  // Toggle done
  await firstItem.getByTestId('task-done').click();
  await expect(firstItem).toHaveClass(/done/);

  // Delete
  await firstItem.getByTestId('task-remove').click();
  await expect(page.getByText('Aucune tâche')).toBeVisible();
});
```

> Astuces de stabilité : utilise **roles ARIA** et `data-testid`; évite les sélecteurs CSS fragiles.

---

## ✅ Pyramide de tests (cible)

- **Unitaires (Jest)** : 60–70 % (composants, store, validators, pipes)
- **Intégration (Jest/TestBed)** : 20–30 % (TaskList <-> TaskItem <-> TaskForm)
- **E2E (Playwright)** : 5–10 % (parcours clés)

---

## 🧪 Exercices notés

1. **UT** : Ajoute un test sur `TaskList` qui vérifie le **computed** `remaining()` après `toggle(id)`. (3 pts)
2. **UT** : Mock `TaskApi.update` pour renvoyer un succès différé et garantir que l’état reste “done=true”. (3 pts)
3. **E2E** : Ajoute un test “Filtre par **Actifs**” (module 2) puis vérifie que seuls les non-terminés s’affichent. (4 pts)

---

## ❓ Quiz (10 QCM/QR + corrigé)

1. Quel **preset** pour Jest avec Angular 20 ? → `jest-preset-angular` ✅
2. Où brancher `setup-jest.ts` ? → `setupFilesAfterEnv` ✅
3. Comment tester un composant **standalone** ? → `TestBed.configureTestingModule({ imports: [Comp] })` ✅
4. Comment observer une **émission d’`output()`** ? → S’abonner à la propriété `.subscribe(...)` ✅
5. Signal : comment lire la valeur dans un test ? → `signalVar()` ✅
6. Mock d’un service injecté ? → Fournir `{ provide: Svc, useValue: {...} }` ✅
7. Playwright : comment réutiliser un dev server ? → `webServer.reuseExistingServer: true` ✅
8. Sélecteur E2E stable recommandé ? → rôles ARIA + `data-testid` ✅
9. Faut-il tout tester en E2E ? → Non, couvrir les **parcours clés**, le reste en UT/IT ✅
10. Vrai/Faux : On peut tester un `computed` en l’appelant comme une fonction. → **Vrai** ✅

---

## ♿ Accessibilité & UX

- Utilise **rôles** et **labels** pour des sélecteurs testables **et** accessibles.
- Ajoute `aria-live` sur les messages (chargement/erreur) → testés via `getByRole('status' | 'alert')`.
- Les tests E2E peuvent intégrer **axe-core** pour un audit a11y rapide.

---

## 📦 Bonus : axe-core dans Playwright (optionnel)

```bash
npm i -D axe-core @axe-core/playwright
```

```ts
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

test('aucune violation a11y majeure', async ({ page }) => {
  await page.goto('/tasks');
  const results = await new AxeBuilder({ page }).analyze();
  expect(results.violations).toEqual([]);
});
```

---

## ✅ Critères de réussite du module

- `npm test` OK (UT verts, couverture ≥ 80 % cœur).
- `npm run e2e` OK (scénario principal vert).
- Sélecteurs stables (rôles/testids), mocks API propres, tests signals.

---

Tu veux que je prépare le **/module 8 — Optimisation & Patterns (ChangeDetection, perf budget, micro-patterns, éventuel aperçu NgRx en bonus)** pour verrouiller les performances avant SSR/SEO (module 9) ?
