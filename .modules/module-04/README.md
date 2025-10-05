Parfait, on avance !
Voici **/module 4 — Formulaires & Validation** (Angular 20, Reactive Forms typés, validators custom + async, messages d’erreur accessibles, mini `ControlValueAccessor`). À coller tel quel dans `./modules/module-04/README.md`.

---

# 📘 Module 4 — Formulaires & Validation (Reactive Forms, Validators, CVA)

## 🎯 Objectifs SMART

- **Spécifique** : Créer un **formulaire typé** pour ajouter/éditer une tâche (titre, priorités, statut) avec validations synchro & asynchro.
- **Mesurable** : Le formulaire empêche la soumission invalide, affiche des erreurs **accessibles**, et met à jour la **TaskList**.
- **Atteignable** : Snippets copiable/collable, prêts à intégrer.
- **Réaliste** : Patterns utilisés en prod (validators partagés, `ControlValueAccessor`, UX des erreurs).
- **Temporel** : 1 semaine (~8 h).

---

## 🗂 Plan de leçon (indicatif)

1. Reactive Forms **standalone** & **typed** (40 min)
2. Validators built-in + **custom sync** (60 min)
3. **Async validator** (disponibilité d’un titre) (60 min)
4. UX erreurs & **a11y** (60 min)
5. **ControlValueAccessor** léger pour un champ custom (60 min)
6. Intégration dans TaskList (40 min)

---

## 🧠 Modèle & types

On réutilise le type `Task` et on ajoute une priorité simple.

`src/app/types.ts`

```ts
export type Task = { id: number; title: string; done: boolean; priority?: 'low' | 'med' | 'high' };
```

---

## 1) Composant `task-form` (standalone)

```bash
ng g c task-form --standalone
```

`src/app/task-form/task-form.ts`

```ts
import { Component, effect, inject, input, output, signal } from '@angular/core';
import {
  ReactiveFormsModule,
  FormBuilder,
  Validators,
  AbstractControl,
  ValidationErrors,
  AsyncValidatorFn,
} from '@angular/forms';
import { debounceTime, map, of, switchMap, timer } from 'rxjs';
import type { Task } from '../types';

function titleMinWords(min = 2) {
  return (control: AbstractControl): ValidationErrors | null => {
    const value = String(control.value ?? '').trim();
    const words = value.split(/\s+/).filter(Boolean);
    return words.length >= min ? null : { minWords: { required: min, actual: words.length } };
  };
}

// Simule une “vérification serveur” d’un titre déjà pris
function titleUnavailableAsync(usedTitles: () => string[]): AsyncValidatorFn {
  return (control) =>
    of(control.value).pipe(
      debounceTime(300),
      switchMap((val) => timer(300).pipe(map(() => val))), // latence simulée
      map((val) => (usedTitles().includes(String(val).trim()) ? { titleTaken: true } : null))
    );
}

@Component({
  selector: 'app-task-form',
  standalone: true,
  imports: [ReactiveFormsModule],
  templateUrl: './task-form.html',
  styleUrls: ['./task-form.scss'],
})
export class TaskForm {
  // Entrées/Sorties (API moderne)
  initial = input<Task | null>(null);
  usedTitles = input<string[]>([]); // pour async validator
  submitted = output<Task>(); // renvoie la tâche construite

  private fb = inject(FormBuilder);

  form = this.fb.nonNullable.group({
    title: this.fb.nonNullable.control<string>('', {
      validators: [Validators.required, Validators.maxLength(80), titleMinWords(2)],
      asyncValidators: [titleUnavailableAsync(() => this.usedTitles())],
      updateOn: 'blur', // UX: asynchrone au blur
    }),
    priority: this.fb.nonNullable.control<'low' | 'med' | 'high'>('med', {
      validators: [Validators.required],
    }),
    done: this.fb.nonNullable.control<boolean>(false),
  });

  // Synchronise l’état initial si présent
  constructor() {
    effect(() => {
      const init = this.initial();
      if (init) {
        this.form.patchValue(
          {
            title: init.title,
            priority: init.priority ?? 'med',
            done: init.done,
          },
          { emitEvent: false }
        );
      }
    });
  }

  get title() {
    return this.form.controls.title;
  }

  submit() {
    if (this.form.invalid) {
      this.form.markAllAsTouched();
      return;
    }
    const value = this.form.getRawValue();
    const t: Task = {
      id: Math.floor(Math.random() * 1e9),
      title: value.title.trim(),
      done: value.done,
      priority: value.priority,
    };
    this.submitted.emit(t);
    this.form.reset({ title: '', priority: 'med', done: false });
  }
}
```

`src/app/task-form/task-form.html`

```html
<form [formGroup]="form" (ngSubmit)="submit()" novalidate aria-labelledby="form-title">
  <h3 id="form-title">Créer / éditer une tâche</h3>

  <div class="field">
    <label for="title">Titre</label>
    <input
      id="title"
      type="text"
      formControlName="title"
      placeholder="Ex. Écrire la doc Angular"
      aria-describedby="title-help title-errors"
      [attr.aria-invalid]="title.invalid && (title.touched || title.dirty)"
    />
    <small id="title-help">Au moins 2 mots, max 80 caractères.</small>

    <div id="title-errors" class="errors" aria-live="polite">
      @if (title.touched || title.dirty) { @if (title.hasError('required')) {
      <p>Le titre est requis.</p>
      } @if (title.hasError('maxlength')) {
      <p>Max 80 caractères.</p>
      } @if (title.hasError('minWords')) {
      <p>Veuillez saisir au moins {{ title.getError('minWords').required }} mots.</p>
      } @if (title.hasError('titleTaken')) {
      <p>Ce titre est déjà utilisé.</p>
      } }
    </div>
  </div>

  <div class="field">
    <label>Priorité</label>
    <div class="row">
      <label><input type="radio" formControlName="priority" value="low" /> Basse</label>
      <label><input type="radio" formControlName="priority" value="med" /> Moyenne</label>
      <label><input type="radio" formControlName="priority" value="high" /> Haute</label>
    </div>
  </div>

  <div class="field">
    <label class="row">
      <input type="checkbox" formControlName="done" />
      <span>Déjà terminée ?</span>
    </label>
  </div>

  <button type="submit" [disabled]="form.pending || form.invalid">Enregistrer</button>
</form>
```

`src/app/task-form/task-form.scss`

```scss
form {
  display: grid;
  gap: 0.75rem;
}
.field {
  display: grid;
  gap: 0.35rem;
}
.row {
  display: flex;
  gap: 1rem;
  align-items: center;
}
.errors {
  color: #b00020;
}
button[disabled] {
  opacity: 0.6;
  cursor: not-allowed;
}
```

---

## 2) Intégration dans `TaskList`

On passe la liste des titres existants à l’async validator et on récupère la tâche soumise.

`src/app/task-list/task-list.html` (extrait – remplace le `<form>` précédent)

```html
<section aria-labelledby="tasks-title">
  <header class="header">
    <h2 id="tasks-title">Mes tâches</h2>
    <p aria-live="polite">Restantes : {{ remaining() }}</p>
  </header>

  <!-- Formulaire réactif -->
  <app-task-form [usedTitles]="tasks().map(t => t.title)" (submitted)="addFromForm($event)" />

  @if (tasks().length === 0) {
  <p role="status">Aucune tâche pour l’instant.</p>
  } @else {
  <ul role="list" class="list">
    @for (t of tasks(); track t.id) {
    <app-task-item [task]="t" (toggle)="toggle($event)" (remove)="remove($event)" />
    }
  </ul>
  }
</section>
```

`src/app/task-list/task-list.ts` (ajoute la méthode)

```ts
addFromForm(t: Task) {
  this.tasks.update(list => [t, ...list]);
}
```

> Bonus : conserve la recherche `?q=` du module 3 : l’async validator utilise `usedTitles` pour éviter les doublons UX.

---

## 3) Contrôle custom avec `ControlValueAccessor` (mini composant)

On crée un **sélecteur de priorité** plus ergonomique (boutons) pour montrer un **CVA** standalone.

```bash
ng g c priority-toggle --standalone
```

`src/app/priority-toggle/priority-toggle.ts`

```ts
import { Component, forwardRef, input } from '@angular/core';
import { NG_VALUE_ACCESSOR, ControlValueAccessor } from '@angular/forms';

type P = 'low' | 'med' | 'high';

@Component({
  selector: 'app-priority-toggle',
  standalone: true,
  templateUrl: './priority-toggle.html',
  styleUrls: ['./priority-toggle.scss'],
  providers: [
    {
      provide: NG_VALUE_ACCESSOR,
      useExisting: forwardRef(() => PriorityToggle),
      multi: true,
    },
  ],
})
export class PriorityToggle implements ControlValueAccessor {
  disabled = false;
  value: P = 'med';

  writeValue(v: P) {
    this.value = v ?? 'med';
  }
  onChange = (_: P) => {};
  onTouched = () => {};
  registerOnChange(fn: any) {
    this.onChange = fn;
  }
  registerOnTouched(fn: any) {
    this.onTouched = fn;
  }
  setDisabledState(isDisabled: boolean) {
    this.disabled = isDisabled;
  }

  set(v: P) {
    if (this.disabled) return;
    this.value = v;
    this.onChange(v);
    this.onTouched();
  }
}
```

`src/app/priority-toggle/priority-toggle.html`

```html
<div class="prio" role="group" aria-label="Choisir la priorité">
  <button type="button" [class.active]="value==='low'" (click)="set('low')">Basse</button>
  <button type="button" [class.active]="value==='med'" (click)="set('med')">Moyenne</button>
  <button type="button" [class.active]="value==='high'" (click)="set('high')">Haute</button>
</div>
```

`src/app/priority-toggle/priority-toggle.scss`

```scss
.prio {
  display: flex;
  gap: 0.5rem;
}
button {
  padding: 0.4rem 0.7rem;
  border-radius: 0.5rem;
}
button.active {
  outline: 2px solid #444;
  font-weight: 600;
}
```

**Remplacer** le groupe radio dans `task-form.html` par :

```html
<div class="field">
  <label>Priorité</label>
  <app-priority-toggle formControlName="priority" />
</div>
```

…et **importer** le composant dans `task-form.ts` :

```ts
import { PriorityToggle } from '../priority-toggle/priority-toggle';
@Component({
  // ...
  imports: [ReactiveFormsModule, PriorityToggle],
  // ...
})
export class TaskForm {
  /* ... */
}
```

---

## 📝 Exercice noté

**Sujet :**

1. Ajouter un champ **date d’échéance** (optionnel) avec un **validator custom** : la date ne doit pas être dans le passé.
2. Ajouter un **async validator** sur le titre qui refuse les titres **trop proches** (distance de Levenshtein ≤ 2) par rapport aux titres existants (simule côté client).
3. Afficher des **erreurs accessibles** pour la date.

**Barème (10 pts)**

- Validator date (3)
- Async “proximité titre” (4)
- Messages d’erreur a11y (3)

---

## ❓ Quiz (10 QCM/QR + corrigé)

1. Avec **Reactive Forms** modernes, comment créer un control **typé string** ?
   → `fb.nonNullable.control<string>('')` ✅
2. À quoi sert `updateOn: 'blur'` ?
   → À déclencher la validation/sync sur perte de focus ✅
3. Différence principale `Validators.required` vs custom validator ?
   → Built-in vs fonction renvoyant `ValidationErrors|null` ✅
4. Un **async validator** renvoie…
   → Un `Observable<ValidationErrors|null>` ✅
5. Où placer les erreurs accessibles ?
   → Dans une zone `aria-live="polite"` reliée par `aria-describedby` ✅
6. Que doit implémenter un composant **ControlValueAccessor** ?
   → `writeValue`, `registerOnChange`, `registerOnTouched`, `setDisabledState` ✅
7. Comment empêcher la soumission si le form est invalide ?
   → `[disabled]="form.pending || form.invalid"` sur le bouton ✅
8. Comment réinitialiser le form avec des valeurs par défaut ?
   → `form.reset({ title:'', priority:'med', done:false })` ✅
9. Pourquoi centraliser des validators dans un fichier dédié ?
   → Réutilisabilité et tests unitaires facilités ✅
10. Vrai/Faux : Les Reactive Forms empêchent totalement l’usage de Signals.
    → **Faux** : on peut combiner, les RF restent la base pour forms complexes ✅

---

## ♿ Accessibilité & SEO (rappel)

- Champs associés à leurs labels (`for`/`id`).
- `aria-describedby` liant aide + erreurs.
- `aria-invalid` dynamique.
- Zones d’erreurs en `aria-live="polite"`.
- Boutons accessibles au clavier (focus visible).

---

## ✅ Critères de réussite

- Formulaire typé, validations actives, UX erreurs propre.
- Async validator opérationnel.
- CVA utilisé pour la priorité.
- Intégration OK avec la TaskList (soumission → ajout).

---

On attaque le **/module 5 — Services, Injection & HTTP** (providers standalone, `HttpClient`, interception, gestion d’erreurs, mock API puis vraie API) ?
