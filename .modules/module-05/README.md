📘 Module 5 — Services, Injection & HTTP (Angular 20)
🎯 Objectifs SMART

Spécifique : Créer un service standalone pour Task avec HttpClient, branché à l’UI.

Mesurable : Lister/ajouter/mettre à jour/supprimer via API, gérer erreurs et chargements (signals).

Atteignable : Snippets copiables + intégration progressive.

Réaliste : Interceptor Auth, mapping d’erreurs, retry et annulation.

Temporel : 1 semaine (~8 h).

🗂 Plan de leçon

HttpClient & providers standalone (40 min)

Service TaskApi (CRUD typé) (60 min)

Store avec signals (loading/error/data) (60 min)

Interceptor Auth + Error (60 min)

Retry exponentiel, annulation (60 min)

Intégration dans TaskList/TaskForm (40 min)

🧠 Rappels & types

src/app/types.ts

export type Task = { id: number; title: string; done: boolean; priority?: 'low'|'med'|'high' };

src/app/env.ts (simplifié pour le module)

export const ENV = {
apiUrl: 'http://localhost:3000', // à adapter plus tard (Firebase/Vercel)
authToken: 'dev-demo-token' // à remplacer par un vrai flux auth
};

1. Activer HttpClient (standalone)

Dans src/main.ts (ou où tu bootstrap) :

import { bootstrapApplication } from '@angular/platform-browser';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { App } from './app/app';
import { authInterceptor } from './app/core/auth.interceptor';
import { errorInterceptor } from './app/core/error.interceptor';

bootstrapApplication(App, {
providers: [
provideHttpClient(
withInterceptors([authInterceptor, errorInterceptor])
),
],
});

Crée un dossier src/app/core/ pour les interceptors & utilitaires.

2. Service API CRUD typé

src/app/core/task-api.ts

import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { ENV } from '../env';
import type { Task } from '../types';
import { Observable } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class TaskApi {
private http = inject(HttpClient);
private base = `${ENV.apiUrl}/tasks`;

list(): Observable<Task[]> {
return this.http.get<Task[]>(this.base);
}

get(id: number): Observable<Task> {
return this.http.get<Task>(`${this.base}/${id}`);
}

create(payload: Omit<Task, 'id'>): Observable<Task> {
return this.http.post<Task>(this.base, payload);
}

update(id: number, payload: Partial<Task>): Observable<Task> {
return this.http.patch<Task>(`${this.base}/${id}`, payload);
}

remove(id: number): Observable<void> {
return this.http.delete<void>(`${this.base}/${id}`);
}
}

Ici on utilise providedIn: 'root' (service global) et des types stricts.

3. Store Signals + side-effects HTTP

src/app/core/task.store.ts

import { Injectable, computed, signal, inject } from '@angular/core';
import type { Task } from '../types';
import { TaskApi } from './task-api';
import { catchError, finalize, of, tap } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class TaskStore {
private api = inject(TaskApi);

// État
tasks = signal<Task[]>([]);
loading = signal(false);
error = signal<string | null>(null);

remaining = computed(() => this.tasks().filter(t => !t.done).length);

load() {
this.loading.set(true);
this.error.set(null);
this.api.list().pipe(
tap(list => this.tasks.set(list)),
catchError(err => {
this.error.set('Impossible de charger les tâches.');
return of([]);
}),
finalize(() => this.loading.set(false))
).subscribe();
}

// Création (optimiste)
create(payload: Omit<Task, 'id'>) {
const optimistic: Task = { id: Date.now(), ...payload };
const prev = this.tasks();
this.tasks.set([optimistic, ...prev]);

    this.api.create(payload).pipe(
      tap(real => {
        // remplace l’optimiste par le retour serveur
        this.tasks.set([real, ...prev]);
      }),
      catchError(_ => {
        // rollback
        this.tasks.set(prev);
        this.error.set('Création échouée.');
        return of(null);
      })
    ).subscribe();

}

toggle(id: number) {
const prev = this.tasks();
const next = prev.map(t => t.id === id ? { ...t, done: !t.done } : t);
this.tasks.set(next);

    const target = next.find(t => t.id === id)!;
    this.api.update(id, { done: target.done }).pipe(
      catchError(_ => {
        this.tasks.set(prev); // rollback
        this.error.set('Mise à jour échouée.');
        return of(null);
      })
    ).subscribe();

}

remove(id: number) {
const prev = this.tasks();
const next = prev.filter(t => t.id !== id);
this.tasks.set(next);

    this.api.remove(id).pipe(
      catchError(_ => {
        this.tasks.set(prev); // rollback
        this.error.set('Suppression échouée.');
        return of(null);
      })
    ).subscribe();

}
}

Pattern “optimistic UI” + rollback si l’API échoue.

4. Interceptors : Auth & Error mapping

src/app/core/auth.interceptor.ts

import { HttpInterceptorFn } from '@angular/common/http';
import { ENV } from '../env';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
const cloned = req.clone({
setHeaders: { Authorization: `Bearer ${ENV.authToken}` }
});
return next(cloned);
};

src/app/core/error.interceptor.ts

import { HttpErrorResponse, HttpInterceptorFn } from '@angular/common/http';

export const errorInterceptor: HttpInterceptorFn = (req, next) => {
return next(req).pipe({
error: (err: unknown) => {
if (err instanceof HttpErrorResponse) {
// Ici tu peux logger vers un service, Sentry, etc.
console.error(`[HTTP ${err.status}] ${req.method} ${req.url}`, err.error);
}
throw err; // on propage, le store gère les messages UX
}
} as any);
};

5. Retry exponentiel & annulation

Utilitaire retryBackoff simple :

src/app/core/retry.ts

import { delay, mergeMap, of, throwError } from 'rxjs';

export function retryBackoff(max = 3, baseMs = 250) {
return <T>(src: any) =>
src.pipe(
mergeMap((val: T, i: number) => of(val).pipe(delay(0))), // passthrough
// Cette implémentation illustrée s’emploie souvent via catchError + timer.
);
}
// 👉 En pratique, utilise rxjs 'retry' ou 'retryWhen' avec 'scan' + 'timer' pour un vrai backoff.

Annulation dans un composant via takeUntilDestroyed :

import { Component, inject, OnInit, DestroyRef } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { TaskStore } from '../core/task.store';

@Component({
selector: 'app-some',
standalone: true,
template: `...`,
})
export class SomeComp implements OnInit {
private store = inject(TaskStore);
private destroyRef = inject(DestroyRef);

ngOnInit() {
// Exemple: écouter une requête ou un stream et annuler à la destruction
// this.store.api.list().pipe(takeUntilDestroyed(this.destroyRef)).subscribe();
}
}

Pour rester focalisés, on applique retry plus tard sur une opération ciblée (ex: list()).

6. Intégration UI (TaskList + TaskForm)

Brancher le store dans task-list.ts :

import { Component, computed, inject, signal } from '@angular/core';
import { TaskStore } from '../core/task.store';
import { TaskItem } from '../task-item/task-item';
import { TaskForm } from '../task-form/task-form';
import type { Task } from '../types';

@Component({
selector: 'app-task-list',
standalone: true,
imports: [TaskItem, TaskForm],
templateUrl: './task-list.html',
styleUrls: ['./task-list.scss'],
})
export class TaskList {
private store = inject(TaskStore);

tasks = this.store.tasks;
remaining = this.store.remaining;
loading = this.store.loading;
error = this.store.error;

ngOnInit() {
this.store.load();
}

addFromForm(t: Task) { this.store.create({ title: t.title, done: t.done, priority: t.priority }); }
toggle(id: number) { this.store.toggle(id); }
remove(id: number) { this.store.remove(id); }
}

Adapter task-list.html pour les états :

<section aria-labelledby="tasks-title">
  <header class="header">
    <h2 id="tasks-title">Mes tâches</h2>
    <p aria-live="polite">Restantes : {{ remaining() }}</p>
  </header>

<app-task-form
[usedTitles]="tasks().map(t => t.title)"
(submitted)="addFromForm($event)"
/>

@if (loading()) {
<p role="status">Chargement…</p>
} @else if (error()) {
<p role="alert">{{ error() }}</p>
} @else if (tasks().length === 0) {
<p role="status">Aucune tâche pour l’instant.</p>
} @else {
<ul role="list" class="list">
@for (t of tasks(); track t.id) {
<app-task-item
[task]="t"
(toggle)="toggle($event)"
          (remove)="remove($event)"
/>
}
</ul>
}

</section>

🧪 API mock pour local (option rapide)

Si tu n’as pas d’API prête, lance un JSON Server local (dev only) :

npm i -D json-server

db.json

{
"tasks": [
{ "id": 1, "title": "Découvrir Angular 20", "done": false },
{ "id": 2, "title": "Brancher TaskApi", "done": false }
]
}

package.json (scripts)

{
"scripts": {
"api": "json-server --watch db.json --port 3000"
}
}

Lance dans un autre terminal :

npm run api

📝 Exercice noté

Sujet :

Implémente un bouton “Rafraîchir” qui relance store.load() avec un petit spinner de bouton (état loading).

Ajoute une mise à jour du titre depuis task-item (icône ✎ → input inline) et propage au store via update(id, { title }).

Implémente un retry(2) sur TaskApi.list() (enrichis load()).

Barème (10 pts)

Bouton refresh avec état visuel (2)

Inline edit + update API (4)

Retry sur load + gestion erreurs claire (4)

❓ Quiz (10 QCM/QR + corrigé)

Comment fournis-tu HttpClient en standalone ?
→ provideHttpClient() au bootstrap ✅

Avantage d’un interceptor canMatch… euh non 😄… d’un interceptor HTTP ?
→ Centraliser Auth/Erreur/Headers sans toucher chaque appel ✅

Différence Service API vs Store signals ?
→ API = I/O réseau typé ; Store = état local + logique UI/optimisme ✅

Que renvoie HttpClient.get<T>() ?
→ Observable<T> ✅

Comment gères-tu une UI optimiste ?
→ Mettre à jour localement puis rollback si l’API échoue ✅

Où afficher les messages d’erreur pour l’accessibilité ?
→ Élément avec role="alert" ou aria-live="polite" ✅

Pourquoi withInterceptors([...]) ?
→ Composer plusieurs interceptors proprement ✅

Comment annuler proprement un flux dans un composant Angular 20 ?
→ takeUntilDestroyed() ✅

Où stocker apiUrl et token en dev ?
→ Fichier d’env/config (ou env publics contrôlés), jamais en dur en prod ✅

Vrai/Faux : HttpClient sait typer les réponses.
→ Vrai (via génériques) ✅

♿ Accessibilité & UX

États clairs : loading → status, error → alert, succès → retour visuel.

Boutons avec libellés explicites et focus visible.

Ne bloque pas le clavier (pas de spinners non focusables).

✅ Critères de réussite

Données chargées depuis API mock et affichées.

Création/Toggle/Suppression fonctionnent avec optimistic UI + rollback.

Interceptors actifs et logs d’erreurs pertinents.

Exercice (refresh + inline edit + retry) validé.

Tu veux qu’on passe au /module 6 — Signals & RxJS “pro” (computed/derived state, effects, orchestration avec RxJS quand c’est pertinent, patterns perf) pour solidifier l’état et préparer les tests (module 7) ?
