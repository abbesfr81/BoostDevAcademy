Parfait 🙌 je vais régénérer le **/module 1** avec le **naming Angular 20 (sans `.component`)** pour que ce soit 100 % à jour. Tu pourras coller directement ce contenu dans `./modules/module-01/README.md`.

---

# 📘 Module 1 — Angular 20 “from scratch” (Standalone, Control Flow, Signals)

## 🎯 Objectifs SMART

- **Spécifique** : Créer un projet Angular 20 moderne, prêt pour la suite du cours.
- **Mesurable** : Lancer l’app, afficher des données avec `@if/@for`, et manipuler un **signal**.
- **Atteignable** : Pas-à-pas reproductible.
- **Réaliste** : Couvre les fondamentaux réellement utilisés en prod.
- **Temporel** : 1 semaine (~8 h).

---

## 🗂 Plan de leçon

1. Vision Angular 20 & nouveautés (20 min)
2. Setup env (Node 22, CLI, VS Code) (40 min)
3. Création projet + run (60 min)
4. Standalone Components & routing moderne (90 min)
5. Nouveau control flow `@if/@for` (60 min)
6. Signals (état local réactif) (90 min)
7. Qualité : ESLint/Prettier + scripts npm (40 min)

---

## 🖥️ Démo guidée

### 1) Créer un projet Angular 20

```bash
npm install -g @angular/cli

ng new taskflow --routing --style=scss
cd taskflow

npm start
# → http://localhost:4200
```

👉 Tu obtiens :

```
src/app/
  app.ts
  app.html
  app.scss
  app.spec.ts
  app.routes.ts
```

---

### 2) Créer un composant Standalone

```bash
ng generate component hello --standalone
```

👉 Cela crée :

```
src/app/hello/
  hello.ts
  hello.html
  hello.scss
  hello.spec.ts
```

---

### 3) Exemple `hello.ts` avec Signals & Control Flow

```ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-hello',
  standalone: true,
  templateUrl: './hello.html',
  styleUrls: ['./hello.scss'],
})
export class Hello {
  title = signal('Hello Angular 20 🚀');
  items = signal<{ id: number; label: string }[]>([]);
  private nextId = 1;

  addItem() {
    const id = this.nextId++;
    this.items.update((list) => [...list, { id, label: `Item ${id}` }]);
  }
}
```

### 4) Template `hello.html`

```html
<h2>{{ title() }}</h2>

@if (items().length === 0) {
<p>Aucune donnée pour l’instant.</p>
} @else {
<ul>
  @for (item of items(); track item.id) {
  <li>{{ item.label }}</li>
  }
</ul>
}

<button type="button" (click)="addItem()">Ajouter un item</button>
```

### 5) Intégration dans `app.html`

```html
<h1>Bienvenue dans TaskFlow</h1>
<app-hello></app-hello>
```

---

## 📝 Exercice noté

**Sujet** :
Crée un composant `header` avec :

- Titre “TaskFlow — Gestion de tâches simplifiée”
- Un **signal** `count = signal(0)`
- Bouton “+1” qui incrémente `count`
- Affichage conditionnel avec `@if (count() > 0)`

**Barème (10 pts)**

- Composant standalone correct (2)
- Signal fonctionnel (3)
- `@if` correctement utilisé (3)
- Intégration dans `app.html` (2)

---

## ❓ Quiz rapide

1. Quel est le nom du fichier racine du composant principal ? → `app.ts` ✅
2. Quelle syntaxe moderne remplace `*ngIf` ? → `@if` ✅
3. Comment lit-on la valeur d’un **signal** dans un template ? → `signal()` ✅
4. Quelle commande génère un composant standalone ? → `ng g c name --standalone` ✅
5. Où est défini le routing principal ? → `app.routes.ts` ✅

---

## 📦 Snippets utiles

**Créer projet**

```bash
ng new taskflow --routing --style=scss
```

**Créer composant**

```bash
ng g c hello --standalone
```

**Signal minimal**

```ts
import { signal } from '@angular/core';
const counter = signal(0);
counter.update((v) => v + 1);
console.log(counter()); // 1
```

**Control flow**

```html
@if (list().length === 0) {
<p>Vide</p>
} @for (e of list(); track e.id) {
<div>{{ e.label }}</div>
}
```

---

## ♿ Accessibilité & SEO

- `<h1>` unique dans `app.html`, puis `<h2>` etc.
- Attributs `alt` sur images.
- Vérifie contraste couleurs.
- `<title>TaskFlow — Angular 20</title>` dans `index.html`.

---

## ✅ Critères de réussite

- App lancée en local.
- Un composant standalone avec **Signals**.
- `@if` et `@for` utilisés.
- Scripts npm & linting opérationnels.

---

👉 Voilà ton **Module 1 refondu Angular 20 (naming moderne)**.
Veux-tu que je génère maintenant le **/module 2 — Composants & Templates (TaskList & TaskItem)** avec ce même schéma de fichiers (`task-list.ts`, `task-list.html`, etc.) ?
