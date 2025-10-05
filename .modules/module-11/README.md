Parfait, on enchaîne !
Voici **/module 11 — Accessibilité & i18n** (Angular 20, naming moderne, Standalone, nouveau control flow, Signals) prêt à coller dans `./modules/module-11/README.md`.

---

# 📘 Module 11 — Accessibilité (WCAG AA) & i18n (FR/EN) — Angular 20

## 🎯 Objectifs SMART

- **Spécifique** : Rendre TaskFlow **accessible (WCAG AA)** et **localisable** en FR/EN avec l’i18n Angular.
- **Mesurable** : Lighthouse **Accessibility ≥ 90** ; app construite en **fr** et **en** ; formats (date, devise) localisés.
- **Atteignable** : Snippets copiable/collable, check-lists et tests.
- **Réaliste** : CDK A11y (LiveAnnouncer, TrapFocus), WAI-ARIA APG, Angular i18n officiel.
- **Temporel** : 1 semaine (~8 h).

---

## 🗂 Plan de leçon (indicatif)

1. Fondamentaux A11y (structure, roles, focus, clavier)
2. CDK A11y : **LiveAnnouncer**, **cdkTrapFocus**, focus management
3. Marquage i18n (`i18n`, ICU) + extraction XLIFF
4. Locales & formats (date, nombre, devise) via `LOCALE_ID`
5. Builds localisées (FR/EN), tests Lighthouse/axe

---

## 1) Fondamentaux A11y (WCAG AA)

- **Structure sémantique** : un seul `<h1>` par page, titres hiérarchisés.
- **Navigation clavier** : ordre Tab logique, **liens actifs** (`aria-current="page"`), pièges focus interdits.
- **Annonces d’état** : `role="status"` (info), `role="alert"` (erreur), zones `aria-live="polite"`.
- **Contrastes** : ratio ≥ 4.5:1 pour le texte normal.
- **WAI-ARIA APG** : applique les patrons officiels pour menus, dialogs, etc. (référence essentielle). ([W3C][1])

**Skip link** (aller au contenu) — dans `app.html` :

```html
<a class="skip-link" href="#main">Aller au contenu principal</a>
<nav aria-label="Navigation principale">...</nav>
<main id="main" tabindex="-1">
  <router-outlet />
</main>
```

CSS minimal :

```scss
.skip-link {
  position: absolute;
  left: -9999px;
}
.skip-link:focus {
  left: 1rem;
  top: 1rem;
  background: #000;
  color: #fff;
  padding: 0.5rem 0.75rem;
}
```

---

## 2) CDK A11y utile (Angular CDK)

### 2.1 LiveAnnouncer — annoncer un événement (création, suppression…)

```ts
import { Component, inject } from '@angular/core';
import { LiveAnnouncer } from '@angular/cdk/a11y';

@Component({
  selector: 'app-toast-a11y',
  standalone: true,
  template: `<ng-content />`,
})
export class ToastA11y {
  private live = inject(LiveAnnouncer);
  success(msg: string) {
    this.live.announce(msg, 'polite');
  }
  error(msg: string) {
    this.live.announce(msg, 'assertive');
  }
}
```

> **Pourquoi** : annonces fiables pour lecteurs d’écran (complémente `aria-live`). ([angular.dev][2])

### 2.2 Focus trap pour modales (si tu ajoutes un dialog)

```html
<div cdkTrapFocus>
  <!-- contenu modal -->
</div>
```

> `cdkTrapFocus` confine le focus au dialog (bonne pratique modale). ([angular.dev][2])

---

## 3) Marquer le texte pour traduction (Angular i18n)

Dans les templates, utilise l’attribut **`i18n`** et des **ICU** pour pluriels :

```html
<h1 i18n="@@tasksTitle">Mes tâches</h1>

<p i18n="@@remaining">
  Vous avez { remaining, plural, =0 {aucune tâche} one {# tâche} other {# tâches} }.
</p>

<button i18n="@@add">Ajouter</button>
```

> `i18n` est l’attribut officiel ; ICU gère pluriels/genres. ([angular.dev][3])

Extraction :

```bash
ng extract-i18n --format=xlf --output-path src/locale
# => src/locale/messages.xlf
```

Crée tes fichiers traduits (ex. `messages.fr.xlf`, `messages.en.xlf`) et remplis les `<target>`.

---

## 4) Locales & formats (dates, nombres, devises)

### 4.1 Fournir la locale & charger les règles

`src/main.ts`

```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { LOCALE_ID, importProvidersFrom } from '@angular/core';
import { registerLocaleData } from '@angular/common';
import localeFr from '@angular/common/locales/fr';
import { App } from './app/app';

registerLocaleData(localeFr);

bootstrapApplication(App, {
  providers: [{ provide: LOCALE_ID, useValue: 'fr' }],
});
```

Formats localisés dans les templates :

```html
<p>{{ today | date:'longDate' }}</p>
<p>{{ price | currency:'EUR':'symbol':'1.2-2' }}</p>
```

> `LOCALE_ID` pilote DatePipe/Number/Currency/ICU. ([angular.dev][4])

> 💡 Tu peux aussi détecter la langue navigateur et fournir dynamiquement `LOCALE_ID` au bootstrap si tu n’utilises **pas** la localisation multi-build. (Toujours enregistrer la locale avec `registerLocaleData` avant.) ([angular.dev][4])

---

## 5) Builds localisées FR/EN (multi-sortie)

Déclare les locales dans `angular.json` :

```json
{
  "projects": {
    "taskflow": {
      "architect": {
        "build": {
          "options": { "localize": true },
          "configurations": {
            "production": {
              "i18n": {
                "sourceLocale": "fr",
                "locales": {
                  "en": "src/locale/messages.en.xlf"
                }
              }
            }
          }
        }
      }
    }
  }
}
```

Build **toutes** les langues :

```bash
ng build --configuration production --localize
# => dist/taskflow/browser/fr/ ... et /en/ ...
```

Ou une seule :

```bash
ng build --configuration production --localize=en
```

> La config `i18n` (sourceLocale + map des fichiers) est la méthode officielle. ([angular.dev][5])

---

## 6) Intégration i18n dans TaskFlow (extraits)

### 6.1 `task-list.html`

```html
<h2 i18n="@@tasksTitle">Mes tâches</h2>

<p aria-live="polite" i18n="@@remaining">
  Restantes : { remaining, plural, =0 {aucune} one {#} other {#} }.
</p>

<form class="search" (submit)="applyQuery(q.value); $event.preventDefault()">
  <input #q type="search" placeholder="Rechercher…" i18n-placeholder="@@searchPh" />
  <button type="submit" i18n="@@searchBtn">OK</button>
</form>

<button type="button" (click)="clearDone()" i18n="@@clearDone">Supprimer les terminées</button>
```

### 6.2 `task-item.html`

```html
<button
  type="button"
  (click)="onRemove()"
  aria-label="Supprimer la tâche"
  i18n-aria-label="@@removeAria"
>
  ✕
</button>
```

---

## 7) Focus management après navigation

Met le focus sur le `<main>` (ou le premier `<h1>`) après chaque navigation :

```ts
import { Component, inject } from '@angular/core';
import { Router, NavigationEnd } from '@angular/router';
import { filter } from 'rxjs/operators';
import { isPlatformBrowser } from '@angular/common';
import { PLATFORM_ID } from '@angular/core';

@Component({
  selector: 'app-root',
  standalone: true,
  templateUrl: './app.html',
})
export class App {
  private router = inject(Router);
  private isBrowser = isPlatformBrowser(inject(PLATFORM_ID));

  constructor() {
    if (!this.isBrowser) return;
    this.router.events.pipe(filter((e) => e instanceof NavigationEnd)).subscribe(() => {
      document.getElementById('main')?.focus();
    });
  }
}
```

> Conforme APG : focus clair & prévisible, surtout après changements de page. ([W3C][6])

---

## 8) Raccourcis clavier (exemple utile)

Ex. ouvrir la recherche avec `Ctrl+/` :

```ts
import { Component, HostListener, ViewChild, ElementRef } from '@angular/core';

@Component({
  selector: 'app-search',
  standalone: true,
  template: `<input #q type="search" placeholder="Rechercher…" aria-label="Rechercher" />`,
})
export class Search {
  @ViewChild('q') q!: ElementRef<HTMLInputElement>;

  @HostListener('document:keydown', ['$event'])
  onKey(e: KeyboardEvent) {
    if ((e.ctrlKey || e.metaKey) && e.key === '/') {
      e.preventDefault();
      this.q?.nativeElement.focus();
    }
  }
}
```

> Pour les widgets complexes, suis l’APG (rôles/comportements clavier). ([W3C][6])

---

## 🧪 Tests A11y & i18n

- **Lighthouse** → onglet Accessibility (Cible ≥ 90).
- **axe-core + Playwright** (intégré au module 7).
- **Test SSR** : le texte traduit **doit** être présent dans le HTML côté serveur sur les pages publiques (module 9).

---

## 📝 Exercice noté

1. Ajoute le marquage `i18n` sur TaskList/TaskItem (boutons, placeholders, messages d’état) + ICU pour le pluriel.
2. Configure **builds FR/EN** et sers `/en/` sur un sous-chemin (ou sous-domaine).
3. Implémente **LiveAnnouncer** pour annoncer “Tâche ajoutée”, “Tâche supprimée” et les erreurs réseau.

**Barème (10 pts)**

- Marquage i18n + ICU correct (4)
- Builds localisées OK (3)
- Annonces A11y via LiveAnnouncer (3)

---

## ❓ Quiz (10 QCM/QR + corrigé)

1. Quel attribut Angular marque une chaîne à traduire ? → `i18n` ✅ ([angular.dev][3])
2. Quel token règle la locale des pipes (dates, nombres) ? → `LOCALE_ID` ✅ ([angular.dev][4])
3. Quel service CDK annonce un message aux lecteurs d’écran ? → `LiveAnnouncer` ✅ ([angular.dev][2])
4. Quelle ressource décrit les comportements clavier à respecter ? → **WAI-ARIA APG** ✅ ([W3C][1])
5. Vrai/Faux : les pluriels se gèrent avec ICU dans les templates i18n. → **Vrai** ✅ ([angular.dev][7])
6. Où déclarer la map locale → fichier de traduction ? → `angular.json` → `i18n.locales` ✅ ([angular.dev][5])
7. Quel rôle pour un message d’erreur prioritaire ? → `role="alert"` ✅ (APG) ([W3C][1])
8. Comment piéger le focus dans une modale ? → `cdkTrapFocus` ✅ ([angular.dev][2])
9. Vrai/Faux : `LiveAnnouncer` remplace `aria-live`. → **Faux** (ils se complètent) ✅ ([angular.dev][2])
10. Pourquoi enregistrer la locale (`registerLocaleData`) ? → Pour activer formats & règles locales côté pipes ✅ ([angular.io][8])

---

## ♿ Check-list A11y (rapide)

- [ ] Skip link fonctionnel vers `#main`
- [ ] Zones `role="status"`/`role="alert"` pour annonces
- [ ] Focus visible, ordre tab cohérent
- [ ] Liens actifs marqués (`aria-current="page"`)
- [ ] Contrastes AA, labels explicites
- [ ] `LiveAnnouncer` branché pour feedback dynamique

---

## ✅ Critères de réussite

- App FR/EN construite, pipes localisés OK.
- Lighthouse A11y ≥ 90 (au moins sur pages publiques).
- Annonces & focus management conformes APG.

---

On finit en beauté avec **/module 12 — CI/CD & Déploiement** (GitHub Actions, tests, build SSR + PWA, déploiement Vercel/Firebase) ?

[1]: https://www.w3.org/WAI/ARIA/apg/?utm_source=chatgpt.com 'ARIA Authoring Practices Guide | APG | WAI'
[2]: https://angular.dev/best-practices/a11y?utm_source=chatgpt.com 'Accessibility'
[3]: https://angular.dev/guide/i18n/prepare?utm_source=chatgpt.com 'Prepare component for translation'
[4]: https://angular.dev/api/core/LOCALE_ID?utm_source=chatgpt.com 'LOCALE_ID'
[5]: https://angular.dev/guide/i18n/merge?utm_source=chatgpt.com 'Merge translations into the application'
[6]: https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/?utm_source=chatgpt.com 'Developing a Keyboard Interface | APG | WAI'
[7]: https://angular.dev/guide/i18n?utm_source=chatgpt.com 'Internationalization • Overview'
[8]: https://angular.io/guide/i18n-common-format-data-locale?utm_source=chatgpt.com 'Format data based on locale'
