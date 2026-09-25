### USER
Je cherche à tester des UserScripts Tampermonkey avec jest et des exports HTML de page d’exemple.

### ASSISTANT
# Tester des UserScripts Tampermonkey avec Jest

Voici une approche complète pour mettre en place ce type de tests.

## 1. Structure du projet

```
project/
├── src/
│   └── monscript.user.js
├── __tests__/
│   └── monscript.test.js
├── __fixtures__/
│   └── page-exemple.html
├── jest.config.js
└── package.json
```

## 2. Configuration de Jest avec jsdom

```bash
npm install --save-dev jest jest-environment-jsdom
```

**jest.config.js**
```js
module.exports = {
  testEnvironment: 'jsdom',
  testMatch: ['**/__tests__/**/*.test.js'],
};
```

## 3. Rendre le script testable

Le principal défi avec les UserScripts est qu'ils s'exécutent directement sur `document`, sans exports. Il faut extraire la logique en fonctions exportables.

**src/monscript.user.js**
```js
// ==UserScript==
// @name         Mon Script
// @match        https://example.com/*
// ==/UserScript==

(function () {
  'use strict';

  function extraireTitre() {
    const el = document.querySelector('h1.titre');
    return el ? el.textContent.trim() : null;
  }

  function ajouterBouton() {
    const bouton = document.createElement('button');
    bouton.textContent = 'Cliquez ici';
    bouton.id = 'mon-bouton';
    document.body.appendChild(bouton);
    return bouton;
  }

  function init() {
    ajouterBouton();
    console.log(extraireTitre());
  }

  // Exécution seule si dans un vrai navigateur (pas en test)
  if (typeof module === 'undefined') {
    init();
  }

  // Export pour les tests
  if (typeof module !== 'undefined') {
    module.exports = { extraireTitre, ajouterBouton, init };
  }
})();
```

## 4. Charger le HTML d'exemple dans les tests

```bash
npm install --save-dev fs-extra
```

**__tests__/monscript.test.js**
```js
const fs = require('fs');
const path = require('path');
const { extraireTitre, ajouterBouton } = require('../src/monscript.user.js');

describe('Mon UserScript', () => {
  beforeEach(() => {
    const html = fs.readFileSync(
      path.resolve(__dirname, '../__fixtures__/page-exemple.html'),
      'utf8'
    );
    document.documentElement.innerHTML = html;
  });

  test('extrait correctement le titre', () => {
    expect(extraireTitre()).toBe('Titre attendu');
  });

  test('ajoute un bouton au DOM', () => {
    ajouterBouton();
    const bouton = document.getElementById('mon-bouton');
    expect(bouton).not.toBeNull();
    expect(bouton.textContent).toBe('Cliquez ici');
  });
});
```

## 5. Gérer les API Tampermonkey (GM_*)

Si votre script utilise `GM_setValue`, `GM_xmlhttpRequest`, etc., il faut les mocker.

**jest.setup.js**
```js
global.GM_setValue = jest.fn();
global.GM_getValue = jest.fn();
global.GM_xmlhttpRequest = jest.fn((opts) => {
  // simuler une réponse
  opts.onload({ responseText: '{}', status: 200 });
});
```

Ajoutez dans `jest.config.js` :
```js
module.exports = {
  testEnvironment: 'jsdom',
  setupFiles: ['./jest.setup.js'],
};
```

## 6. Alternative : babel-plugin pour transformer les UserScripts

Si vous ne voulez pas modifier le code source (par exemple, pour garder un script "pur" utilisable directement dans le navigateur), vous pouvez :

- Utiliser un bundler (esbuild, Rollup) avec un plugin qui strip l'IIFE en mode test
- Ou charger le fichier en tant que texte et l'exécuter dans un contexte `vm` avec un DOM injecté

### Exemple avec `vm` (sans exports)

```js
const vm = require('vm');
const fs = require('fs');

test('exécute le script directement', () => {
  const html = fs.readFileSync('__fixtures__/page.html', 'utf8');
  document.documentElement.innerHTML = html;

  const code = fs.readFileSync('src/monscript.user.js', 'utf8');
  const context = { document, window, console };
  vm.createContext(context);
  vm.runInContext(code, context);

  expect(document.getElementById('mon-bouton')).not.toBeNull();
});
```

Cette approche est plus fidèle au comportement réel mais moins pratique pour tester des fonctions isolées.

---

**Quelques questions pour affiner la réponse :**

1. Vos scripts utilisent-ils des API spécifiques Tampermonkey (`GM_xmlhttpRequest`, `GM_setValue`...) ?
2. Préférez-vous garder le script 100% autonome (sans `module.exports`) ou êtes-vous ok pour ajouter un peu de code de test dedans ?
3. Avez-vous déjà un bundler (Webpack, Rollup, esbuild) dans votre workflow ?

### USER
Comment importer une fonction et la renommer pour éviter les conflits ?

### ASSISTANT
# Importer une fonction en la renommant en JavaScript/Jest

## 1. Avec `require()` (CommonJS)

### Renommer via déstructuration

```js
const { extraireTitre: extraireTitreScript1 } = require('../src/script1.user.js');
const { extraireTitre: extraireTitreScript2 } = require('../src/script2.user.js');

test('les deux scripts extraient différemment', () => {
  expect(extraireTitreScript1()).toBe('Titre A');
  expect(extraireTitreScript2()).toBe('Titre B');
});
```

### Ou en deux étapes

```js
const script1 = require('../src/script1.user.js');
const script2 = require('../src/script2.user.js');

const extraireTitreScript1 = script1.extraireTitre;
const extraireTitreScript2 = script2.extraireTitre;
```

## 2. Avec `import` (ES Modules)

Si vous utilisez Babel ou que Jest est configuré pour ES Modules :

```js
import { extraireTitre as extraireTitreScript1 } from '../src/script1.user.js';
import { extraireTitre as extraireTitreScript2 } from '../src/script2.user.js';
```

## 3. Import complet avec alias de namespace

Utile si vous avez plusieurs fonctions à importer d'un même module :

```js
import * as script1 from '../src/script1.user.js';
import * as script2 from '../src/script2.user.js';

test('...', () => {
  expect(script1.extraireTitre()).toBe('Titre A');
  expect(script2.extraireTitre()).toBe('Titre B');
});
```

En CommonJS c'est le comportement par défaut :

```js
const script1 = require('../src/script1.user.js');
const script2 = require('../src/script2.user.js');

script1.extraireTitre();
script2.extraireTitre();
```

## 4. Cas pratique : tester plusieurs UserScripts similaires

```js
const { init: initScriptSiteA } = require('../src/scriptSiteA.user.js');
const { init: initScriptSiteB } = require('../src/scriptSiteB.user.js');
const fs = require('fs');
const path = require('path');

describe('Script Site A', () => {
  beforeEach(() => {
    document.documentElement.innerHTML = fs.readFileSync(
      path.resolve(__dirname, '../__fixtures__/siteA.html'),
      'utf8'
    );
  });

  test('initialise correctement', () => {
    initScriptSiteA();
    expect(document.getElementById('bouton-a')).not.toBeNull();
  });
});

describe('Script Site B', () => {
  beforeEach(() => {
    document.documentElement.innerHTML = fs.readFileSync(
      path.resolve(__dirname, '../__fixtures__/siteB.html'),
      'utf8'
    );
  });

  test('initialise correctement', () => {
    initScriptSiteB();
    expect(document.getElementById('bouton-b')).not.toBeNull();
  });
});
```

## 5. Vérifier votre config Babel pour `import ... as`

Si vous utilisez la syntaxe ES Modules dans un projet Jest classique, assurez-vous d'avoir :

**babel.config.js**
```js
module.exports = {
  presets: [
    ['@babel/preset-env', { targets: { node: 'current' } }],
  ],
};
```

```bash
npm install --save-dev @babel/core @babel/preset-env babel-jest
```

---

**Question :** est-ce que le conflit vient du fait que vous testez plusieurs UserScripts qui exportent une fonction du même nom (ex: `init`), ou plutôt d'un conflit avec une variable globale/déjà déclarée dans votre fichier de test ?

### USER
Jest utilise forcément les modules CommonJS et pas ESM ?

### ASSISTANT
# Non, Jest peut utiliser CommonJS ou ESM

Jest a été conçu à l'origine autour de CommonJS, mais il existe plusieurs façons de travailler avec ESM. Voici les options :

## 1. CommonJS (par défaut, le plus simple)

```js
// Aucune config nécessaire
const { extraireTitre } = require('../src/script.js');
module.exports = { maFonction };
```

C'est le mode "natif" de Jest, sans transformation.

## 2. ESM via Babel (transpilation - le plus courant)

Vous écrivez de l'ESM, mais Babel le transforme en CommonJS **avant** que Jest ne l'exécute. Jest ne voit jamais du vrai ESM.

```bash
npm install --save-dev @babel/core @babel/preset-env babel-jest
```

**babel.config.js**
```js
module.exports = {
  presets: [['@babel/preset-env', { targets: { node: 'current' } }]],
};
```

Ensuite vous pouvez écrire :
```js
import { extraireTitre } from '../src/script.js';
export { maFonction };
```

C'est la solution la plus stable et la plus utilisée avec Jest.

## 3. ESM natif expérimental (sans transpilation)

Jest supporte aussi le "vrai" ESM nativement, mais c'est encore marqué comme **expérimental**.

**package.json**
```json
{
  "type": "module"
}
```

**Lancer les tests avec un flag Node spécifique :**
```bash
node --experimental-vm-modules node_modules/.bin/jest
```

**jest.config.js**
```js
export default {
  testEnvironment: 'jsdom',
};
```

⚠️ Limitations connues avec cette approche :
- Certaines fonctionnalités de mocking (`jest.mock()`) sont moins fiables
- Les performances peuvent être plus lentes
- Écosystème de plugins/transformers moins mature
- Debugging parfois plus complexe

## 4. Recommandation pour votre cas (UserScripts)

Pour tester des UserScripts, je recommande **CommonJS simple** (option 1) ou **Babel** (option 2) :

- **CommonJS** : le plus simple si vous n'avez pas besoin de la syntaxe `import/export` dans vos scripts sources (ce qui est souvent le cas pour un UserScript, qui doit fonctionner de façon autonome dans le navigateur).
  
- **Babel** : utile si vous préférez écrire `import/export` dans vos fichiers de test tout en gardant vos UserScripts en CommonJS ou IIFE classique.

### Exemple hybride typique

```js
// src/monscript.user.js (reste en IIFE/CommonJS pour Tampermonkey)
(function () {
  function extraireTitre() { /* ... */ }
  
  if (typeof module !== 'undefined') {
    module.exports = { extraireTitre };
  }
})();
```

```js
// __tests__/monscript.test.js (peut utiliser ESM si Babel est configuré)
import { extraireTitre } from '../src/monscript.user.js';
```

---

**Question :** avez-vous une raison particulière de vouloir utiliser de l'ESM (contrainte d'outillage, préférence d'écriture) ou c'était juste pour comprendre le fonctionnement de Jest ?

### USER
Comment lancer les tests sur GitHub Actions ?

### ASSISTANT
# Lancer les tests Jest sur GitHub Actions

## 1. Structure de base

Créez le fichier `.github/workflows/tests.yml` :

```yaml
name: Tests

on:
  push:
    branches: [main, master]
  pull_request:
    branches: [main, master]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout du code
        uses: actions/checkout@v4

      - name: Installer Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Installer les dépendances
        run: npm ci

      - name: Lancer les tests
        run: npm test
```

## 2. Version avec matrice multi-versions Node

Utile si vous voulez vérifier la compatibilité sur plusieurs versions :

```yaml
name: Tests

on:
  push:
    branches: [main, master]
  pull_request:
    branches: [main, master]

jobs:
  test:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [18, 20, 22]

    steps:
      - name: Checkout du code
        uses: actions/checkout@v4

      - name: Installer Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: 'npm'

      - name: Installer les dépendances
        run: npm ci

      - name: Lancer les tests
        run: npm test
```

## 3. Vérifier votre `package.json`

Assurez-vous que le script `test` est bien défini :

```json
{
  "scripts": {
    "test": "jest",
    "test:ci": "jest --ci --coverage"
  }
}
```

Le flag `--ci` désactive certains comportements interactifs (comme les snapshots créés automatiquement), ce qui est recommandé en environnement CI.

## 4. Avec couverture de code (coverage)

```yaml
      - name: Lancer les tests avec couverture
        run: npm run test:ci

      - name: Upload coverage (optionnel, ex: Codecov)
        uses: codecov/codecov-action@v4
        with:
          files: ./coverage/lcov.info
```

## 5. Points d'attention spécifiques à votre projet

### jsdom
Comme vous utilisez `testEnvironment: 'jsdom'`, assurez-vous que la dépendance `jest-environment-jsdom` est bien dans `devDependencies` (pas seulement installée localement) :

```bash
npm install --save-dev jest-environment-jsdom
```

### Fixtures HTML
Vérifiez que vos fichiers `__fixtures__/*.html` sont bien commités dans le repo (pas dans un `.gitignore`).

### Cache npm
Le `cache: 'npm'` dans `setup-node` accélère les runs suivants en mettant en cache `~/.npm` selon votre `package-lock.json`.

## 6. Exemple complet avec badge de statut

Ajoutez ceci dans votre `README.md` pour afficher le statut :

```markdown
![Tests](https://github.com/VOTRE_USER/VOTRE_REPO/actions/workflows/tests.yml/badge.svg)
```

## 7. Déclencher aussi sur les Pull Requests d'autres branches

Si vous voulez que ça tourne sur **toutes** les PR, peu importe la branche cible :

```yaml
on:
  push:
    branches: [main]
  pull_request:
```

---

**Question :** utilisez-vous déjà `npm`, ou plutôt `yarn`/`pnpm` ? Cela changerait légèrement la syntaxe des commandes d'installation et le cache à configurer.

### USER
Je souhaite mettre en place TypeScript plus tard. Ce sera utile d’ajouter quand même Babel ?

### ASSISTANT
# Babel n'est pas nécessaire pour TypeScript avec Jest

Il existe deux approches distinctes, sans lien de dépendance entre elles.

## Option A : `ts-jest` (recommandé pour démarrer)

Utilise le compilateur TypeScript directement, sans Babel.

```bash
npm install --save-dev typescript ts-jest @types/jest
```

**jest.config.js**
```js
module.exports = {
  preset: 'ts-jest',
  testEnvironment: 'jsdom',
};
```

**tsconfig.json**
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "CommonJS",
    "strict": true,
    "esModuleInterop": true,
    "types": ["jest", "tampermonkey"]
  }
}
```

### Avantages
- ✅ Fait du **vrai type-checking** pendant les tests (erreurs TS détectées)
- ✅ Config simple, un seul outil à gérer
- ✅ Utilise directement votre `tsconfig.json`

### Inconvénients
- ⚠️ Plus lent (compilation TS complète à chaque run)

## Option B : Babel + `@babel/preset-typescript`

Babel se contente de **retirer les types** sans les vérifier.

```bash
npm install --save-dev @babel/preset-typescript typescript
```

**babel.config.js**
```js
module.exports = {
  presets: [
    ['@babel/preset-env', { targets: { node: 'current' } }],
    '@babel/preset-typescript',
  ],
};
```

### Avantages
- ✅ Plus rapide (pas de vérification de types)
- ✅ Cohérent si vous utilisez déjà Babel pour autre chose (JSX, plugins...)

### Inconvénients
- ⚠️ **Aucune vérification de types** pendant les tests → il faut lancer `tsc --noEmit` séparément (ex: dans un job CI dédié)
- ⚠️ Deux configs à maintenir (Babel + tsconfig)

## Ma recommandation pour votre cas

Pour des UserScripts (généralement peu de code, pas de JSX, pas de syntaxe exotique), **`ts-jest` seul est suffisant**. Pas besoin d'installer Babel maintenant.

### Migration progressive suggérée

```
Étape 1 (actuel)  : Jest + CommonJS, pas de Babel, pas de TS
Étape 2 (futur)   : Ajout de ts-jest + renommage .js → .ts
```

Pas d'étape intermédiaire Babel nécessaire.

## Si vous ajoutez `ts-jest` : exemple de config finale

```js
// jest.config.js
module.exports = {
  preset: 'ts-jest',
  testEnvironment: 'jsdom',
  testMatch: ['**/__tests__/**/*.test.ts'],
};
```

```ts
// src/monscript.user.ts
export function extraireTitre(): string | null {
  const el = document.querySelector('h1.titre');
  return el ? el.textContent?.trim() ?? null : null;
}

if (typeof module === 'undefined') {
  // exécution réelle dans Tampermonkey
}
```

```ts
// __tests__/monscript.test.ts
import { extraireTitre } from '../src/monscript.user';

test('extrait le titre', () => {
  document.body.innerHTML = '<h1 class="titre">Bonjour</h1>';
  expect(extraireTitre()).toBe('Bonjour');
});
```

---

**Seul cas où Babel devient utile** : si vous prévoyez d'utiliser des fonctionnalités JS très récentes non supportées par le TypeScript/Node que vous ciblez, ou si vous ajoutez du JSX/React plus tard. Est-ce votre cas, ou votre projet reste-t-il purement UserScript/DOM classique ?

### USER
OK, le véritable gain que je veux avoir, c’est de pouvoir réutiliser des modules de lib dans mes scripts. Le but étant d’avoir un userscript indépendant (standalone) sans dépendance extérieures à l’exécution

### ASSISTANT
# Objectif : bundler du code réutilisable en un seul fichier standalone

C'est effectivement un besoin différent du testing. Il vous faut un **bundler** (pas Babel), qui va regrouper vos modules internes en un seul fichier `.user.js` autonome, sans toucher aux dépendances Tampermonkey natives (`GM_*`).

## Architecture recommandée

```
project/
├── src/
│   ├── lib/
│   │   ├── http.ts          # fonctions réutilisables
│   │   ├── dom-utils.ts
│   │   └── storage.ts
│   ├── scripts/
│   │   ├── siteA.user.ts    # point d'entrée du script 1
│   │   └── siteB.user.ts    # point d'entrée du script 2
├── dist/
│   ├── siteA.user.js        # bundle final, à installer dans Tampermonkey
│   └── siteB.user.js
├── __tests__/
├── jest.config.js
├── esbuild.config.js
└── tsconfig.json
```

## Outil recommandé : **esbuild**

Rapide, simple, gère TypeScript nativement (sans Babel), et permet d'injecter le bloc de métadonnées Tampermonkey via un "banner".

```bash
npm install --save-dev esbuild
```

### `esbuild.config.js`

```js
const esbuild = require('esbuild');
const fs = require('fs');

const banner = `// ==UserScript==
// @name         Site A Script
// @match        https://sitea.com/*
// @grant        GM_setValue
// @grant        GM_getValue
// ==/UserScript==
`;

esbuild.build({
  entryPoints: ['src/scripts/siteA.user.ts'],
  bundle: true,
  outfile: 'dist/siteA.user.js',
  format: 'iife',       // encapsule tout, comme un vrai UserScript
  target: 'es2020',
  banner: { js: banner },
  minify: false,         // gardez false pour du code lisible/débuggable
}).catch(() => process.exit(1));
```

Lancez avec :
```bash
node esbuild.config.js
```

## Exemple de code source réutilisable

**src/lib/dom-utils.ts**
```ts
export function extraireTitre(): string | null {
  const el = document.querySelector('h1.titre');
  return el ? el.textContent?.trim() ?? null : null;
}

export function ajouterBouton(texte: string): HTMLButtonElement {
  const bouton = document.createElement('button');
  bouton.textContent = texte;
  document.body.appendChild(bouton);
  return bouton;
}
```

**src/lib/storage.ts**
```ts
// GM_* est disponible globalement à l'exécution dans Tampermonkey
declare const GM_setValue: (key: string, value: unknown) => void;
declare const GM_getValue: (key: string, defaultValue?: unknown) => unknown;

export function sauvegarder(cle: string, valeur: unknown): void {
  GM_setValue(cle, valeur);
}

export function charger<T>(cle: string, defaut: T): T {
  return GM_getValue(cle, defaut) as T;
}
```

**src/scripts/siteA.user.ts**
```ts
import { extraireTitre, ajouterBouton } from '../lib/dom-utils';
import { sauvegarder, charger } from '../lib/storage';

function init() {
  const titre = extraireTitre();
  sauvegarder('dernierTitre', titre);
  ajouterBouton('Cliquez ici');
}

init();
```

Une fois bundlé, `dist/siteA.user.js` contient **tout** le code (lib + script), en un seul fichier IIFE, prêt à être installé dans Tampermonkey.

## Comment Jest s'intègre là-dedans

**Jest teste les sources non bundlées**, directement via `ts-jest`, sans passer par esbuild :

```ts
// __tests__/dom-utils.test.ts
import { extraireTitre, ajouterBouton } from '../src/lib/dom-utils';

test('extrait le titre', () => {
  document.body.innerHTML = '<h1 class="titre">Bonjour</h1>';
  expect(extraireTitre()).toBe('Bonjour');
});
```

```ts
// __tests__/siteA.test.ts
// Note: on importe les fonctions individuelles, pas le script "init"
import { extraireTitre } from '../src/lib/dom-utils';
import { charger } from '../src/lib/storage';

// GM_* doit être mocké globalement pour les tests
beforeEach(() => {
  global.GM_setValue = jest.fn();
  global.GM_getValue = jest.fn().mockReturnValue('valeur test');
});

test('charge la valeur stockée', () => {
  expect(charger('dernierTitre', 'défaut')).toBe('valeur test');
});
```

Deux mondes séparés :
- **Jest** → teste les modules TS sources indépendamment, avec DOM jsdom et mocks GM_*
- **esbuild** → produit le fichier final standalone à partir de ces mêmes sources

## Scripts npm pratiques

```json
{
  "scripts": {
    "test": "jest",
    "build": "node esbuild.config.js",
    "build:watch": "node esbuild.config.js --watch",
    "typecheck": "tsc --noEmit"
  }
}
```

## Alternative : Rollup

Si vous préférez un écosystème de plugins plus riche (par exemple pour du tree-shaking plus fin ou des transformations spécifiques), Rollup est une bonne alternative à esbuild, avec `@rollup/plugin-typescript` + `rollup-plugin-terser`. Mais pour un usage UserScript, **esbuild est généralement suffisant et plus simple**.

---

**Questions pour affiner :**

1. Avez-vous déjà plusieurs UserScripts qui partageraient la même lib, ou est-ce pour un seul script au départ ?
2. Voulez-vous que je détaille comment gérer plusieurs points d'entrée (plusieurs `.user.js` générés) dans un seul build esbuild ?

### USER
OK pour le point 2

### ASSISTANT
# Build multi-entrées avec esbuild

## Configuration pour plusieurs UserScripts

### `esbuild.config.js`

```js
const esbuild = require('esbuild');
const fs = require('fs');
const path = require('path');

// Un banner différent par script (métadonnées Tampermonkey spécifiques)
const banners = {
  siteA: `// ==UserScript==
// @name         Site A - Extracteur de titres
// @namespace    http://tampermonkey.net/
// @version      1.0.0
// @description  Extrait et sauvegarde les titres du Site A
// @match        https://sitea.com/*
// @grant        GM_setValue
// @grant        GM_getValue
// ==/UserScript==
`,
  siteB: `// ==UserScript==
// @name         Site B - Auto-clic
// @namespace    http://tampermonkey.net/
// @version      1.0.0
// @description  Automatise les clics sur Site B
// @match        https://siteb.com/*
// @grant        GM_xmlhttpRequest
// ==/UserScript==
`,
};

// Détection automatique des points d'entrée dans src/scripts/
const entryDir = 'src/scripts';
const entries = fs
  .readdirSync(entryDir)
  .filter((f) => f.endsWith('.user.ts'))
  .map((f) => path.basename(f, '.user.ts'));

async function buildAll() {
  for (const name of entries) {
    await esbuild.build({
      entryPoints: [`${entryDir}/${name}.user.ts`],
      bundle: true,
      outfile: `dist/${name}.user.js`,
      format: 'iife',
      target: 'es2020',
      banner: { js: banners[name] ?? '' },
      minify: false,
      sourcemap: false, // pas utile pour un fichier standalone final
    });
    console.log(`✅ Build réussi : dist/${name}.user.js`);
  }
}

buildAll().catch((err) => {
  console.error(err);
  process.exit(1);
});
```

## Structure résultante

```
src/
├── lib/
│   ├── dom-utils.ts
│   └── storage.ts
├── scripts/
│   ├── siteA.user.ts
│   └── siteB.user.ts

dist/
├── siteA.user.js    ← lib/dom-utils + lib/storage + scripts/siteA, tout bundlé
└── siteB.user.js    ← lib/storage uniquement + scripts/siteB, tout bundlé
```

Chaque bundle ne contient que le code **réellement utilisé** (esbuild fait du tree-shaking automatique), donc `siteB.user.js` n'embarquera pas `dom-utils.ts` s'il ne l'importe pas.

## Mode watch pour le développement

Ajoutez un flag pour reconstruire automatiquement pendant que vous développez :

```js
// esbuild.config.js (ajout en fin de fichier)

const isWatch = process.argv.includes('--watch');

async function main() {
  if (isWatch) {
    const contexts = await Promise.all(
      entries.map((name) =>
        esbuild.context({
          entryPoints: [`${entryDir}/${name}.user.ts`],
          bundle: true,
          outfile: `dist/${name}.user.js`,
          format: 'iife',
          target: 'es2020',
          banner: { js: banners[name] ?? '' },
        })
      )
    );
    await Promise.all(contexts.map((ctx) => ctx.watch()));
    console.log('👀 Watching...');
  } else {
    await buildAll();
  }
}

main().catch((err) => {
  console.error(err);
  process.exit(1);
});
```

## Scripts npm

```json
{
  "scripts": {
    "test": "jest",
    "build": "node esbuild.config.js",
    "build:watch": "node esbuild.config.js --watch",
    "typecheck": "tsc --noEmit"
  }
}
```

## Externaliser les métadonnées (optionnel, plus propre)

Plutôt que de stocker les banners dans le fichier de config JS, vous pouvez les mettre dans des fichiers séparés :

```
src/scripts/
├── siteA.user.ts
├── siteA.meta.js       ← métadonnées Tampermonkey
├── siteB.user.ts
└── siteB.meta.js
```

**src/scripts/siteA.meta.js**
```js
module.exports = `// ==UserScript==
// @name         Site A - Extracteur de titres
// @version      1.0.0
// @match        https://sitea.com/*
// @grant        GM_setValue
// @grant        GM_getValue
// ==/UserScript==
`;
```

**esbuild.config.js** (ajustement)
```js
const banner = require(`./${entryDir}/${name}.meta.js`);
```

Ça évite d'avoir un gros objet `banners` en dur dans la config, et chaque script garde ses métadonnées à côté de son code.

## Intégration CI/CD complète

```yaml
# .github/workflows/build-and-test.yml
name: Build & Test

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run typecheck
      - run: npm test

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run build
      - name: Upload artefacts
        uses: actions/upload-artifact@v4
        with:
          name: userscripts
          path: dist/*.user.js
```

Ça permet de récupérer les fichiers `.user.js` prêts à l'emploi directement depuis l'onglet "Actions" de GitHub après chaque run réussi.

---

**Question :** voulez-vous aussi automatiser la publication (ex: release GitHub avec les `.user.js` en pièces jointes, pour que les utilisateurs les installent directement via une URL stable) ?

### USER
Parfait, comme archi avec es-build. Mais je voudrais quand même conserver quelques tests de bout en bout avec le script qui agît sur un export de page HTML, comme actuellement, pour être sûr de tester un cas réel. Comment l’intégrer avec le bundler ?

### ASSISTANT
# Intégrer des tests e2e avec le bundler esbuild

Bonne nouvelle : les tests e2e sur les exports HTML n'ont **pas besoin** de passer par le bundle. Ils continuent de tester le code source TypeScript directement (via `ts-jest`), totalement indépendamment d'esbuild. Le bundler n'intervient qu'à la fin, pour produire le fichier final.

## Deux niveaux de tests distincts

```
Tests unitaires   → testent src/lib/*.ts isolément
Tests e2e         → testent src/scripts/*.user.ts avec une fixture HTML complète
```

## 1. Adapter le point d'entrée pour le rendre testable

Le point clé : séparer la **définition** de `init()` de son **exécution automatique**, pour pouvoir la déclencher manuellement dans le test après avoir chargé le HTML.

**src/scripts/siteA.user.ts**
```ts
import { extraireTitre, ajouterBouton } from '../lib/dom-utils';
import { sauvegarder } from '../lib/storage';

export function init(): void {
  const titre = extraireTitre();
  sauvegarder('dernierTitre', titre);
  ajouterBouton('Cliquez ici');
}

// Auto-exécution uniquement en environnement réel (navigateur/Tampermonkey)
// `module` n'existe pas dans le bundle IIFE final, mais existe sous Jest (CommonJS)
if (typeof module === 'undefined') {
  init();
}
```

⚠️ Point important : en format `iife`, esbuild **ne définit pas** `module` sauf si votre code en dépend explicitement pour autre chose. Donc ce garde-fou fonctionne aussi bien dans le bundle final que dans Jest.

## 2. Test e2e sur le script source (pas sur le bundle)

**__tests__/e2e/siteA.e2e.test.ts**
```ts
import fs from 'fs';
import path from 'path';
import { init } from '../../src/scripts/siteA.user';

describe('Site A - test e2e', () => {
  beforeEach(() => {
    // Mock des API Tampermonkey utilisées
    global.GM_setValue = jest.fn();
    global.GM_getValue = jest.fn();

    // Chargement de l'export HTML réel
    const html = fs.readFileSync(
      path.resolve(__dirname, '../../__fixtures__/siteA-export.html'),
      'utf8'
    );
    document.documentElement.innerHTML = html;
  });

  test('extrait le titre et ajoute le bouton sur une vraie page', () => {
    init();

    expect(global.GM_setValue).toHaveBeenCalledWith(
      'dernierTitre',
      expect.any(String)
    );

    const bouton = document.querySelector('button');
    expect(bouton?.textContent).toBe('Cliquez ici');
  });
});
```

C'est exactement le même principe qu'avant : `ts-jest` compile `siteA.user.ts` à la volée, sans passer par esbuild. **Ces tests restent rapides et indépendants du build.**

## 3. (Optionnel mais recommandé) Smoke test sur le bundle final

Les tests ci-dessus valident la **logique**, mais pas que le **bundling lui-même** fonctionne correctement (tree-shaking trop agressif, erreur de syntaxe dans le banner, minification cassée...). Un test complémentaire, exécuté **après** le build, permet de sécuriser ça.

**__tests__/e2e/siteA.bundle.smoke.test.ts**
```ts
import fs from 'fs';
import path from 'path';

describe('Site A - smoke test sur le bundle généré', () => {
  const bundlePath = path.resolve(__dirname, '../../dist/siteA.user.js');

  beforeEach(() => {
    if (!fs.existsSync(bundlePath)) {
      throw new Error(
        'Bundle introuvable. Lancez `npm run build` avant ce test.'
      );
    }

    global.GM_setValue = jest.fn();
    global.GM_getValue = jest.fn();

    const html = fs.readFileSync(
      path.resolve(__dirname, '../../__fixtures__/siteA-export.html'),
      'utf8'
    );
    document.documentElement.innerHTML = html;
  });

  test('le bundle final s’exécute sans erreur et produit le bon résultat', () => {
    const code = fs.readFileSync(bundlePath, 'utf8');

    // Exécute le bundle IIFE dans le contexte jsdom actuel
    expect(() => {
      // eslint-disable-next-line no-eval
      eval(code);
    }).not.toThrow();

    const bouton = document.querySelector('button');
    expect(bouton?.textContent).toBe('Cliquez ici');
  });
});
```

Ce test ne s'exécute que si `dist/siteA.user.js` existe déjà — il faut donc l'exclure du run `npm test` habituel et le lancer séparément après le build.

## 4. Organiser les scripts npm

```json
{
  "scripts": {
    "test": "jest --testPathIgnorePatterns=bundle.smoke",
    "test:smoke": "jest --testPathPattern=bundle.smoke",
    "build": "node esbuild.config.js",
    "typecheck": "tsc --noEmit"
  }
}
```

Ou plus simple, avec deux projets Jest distincts :

**jest.config.js**
```js
module.exports = {
  projects: [
    {
      displayName: 'unit+e2e',
      testEnvironment: 'jsdom',
      testMatch: ['**/__tests__/**/*.test.ts'],
      testPathIgnorePatterns: ['bundle.smoke'],
    },
    {
      displayName: 'smoke',
      testEnvironment: 'jsdom',
      testMatch: ['**/__tests__/**/*.bundle.smoke.test.ts'],
    },
  ],
};
```

## 5. Pipeline CI adapté

L'ordre devient important : le smoke test doit tourner **après** le build.

```yaml
name: Build & Test

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run typecheck
      - run: npm test              # unitaires + e2e (sur sources TS)

  build-and-smoke-test:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run build
      - run: npm run test:smoke    # valide le bundle final
      - name: Upload artefacts
        uses: actions/upload-artifact@v4
        with:
          name: userscripts
          path: dist/*.user.js
```

## Résumé de la stratégie

| Niveau de test | Fichier testé | Vitesse | Détecte |
|---|---|---|---|
| Unitaire | `src/lib/*.ts` | ⚡️ rapide | Bugs de logique isolée |
| E2E (source) | `src/scripts/*.user.ts` + fixture HTML | ⚡️ rapide | Bugs d'intégration lib + DOM réel |
| Smoke (bundle) | `dist/*.user.js` généré | 🐢 après build | Bugs de bundling (tree-shaking, minification, syntaxe banner) |

---

**Question :** votre fixture HTML actuelle (`page-exemple.html`) est-elle un export unique, ou en avez-vous déjà plusieurs par site à gérer (ex: page avec contenu, page vide, page d'erreur...) ? Je peux vous montrer comment organiser plusieurs fixtures par scénario si utile.

### USER
J’ai cette erreur quand je lance les test :
The TypeScript compiler "typescript" (version 7.0.2) does not expose the JavaScript compiler API required by ts-jest. To use TypeScript 7 for project type-checking, install it as "@typescript/native" and alias "@typescript/typescript6" as "typescript" for ts-jest.

### ASSISTANT
# TypeScript 7 = nouveau compilateur natif, incompatible avec ts-jest

## Ce qui se passe

Vous avez probablement installé **TypeScript 7**, qui est la nouvelle version du compilateur **natif** (réécrit en Go, projet connu sous le nom de "tsgo"). Cette version ne fonctionne plus comme un package Node classique et n'expose pas l'API JavaScript sur laquelle `ts-jest` s'appuie pour faire de la vérification de types à la volée.

Pour l'instant, `ts-jest` (et beaucoup d'autres outils de l'écosystème) dépendent encore de l'ancien compilateur JS classique, historiquement distribué sous le nom `typescript`.

## Solution : revenir à TypeScript classique (5.x)

C'est la solution la plus simple et la plus fiable actuellement.

```bash
npm uninstall typescript
npm install --save-dev typescript@^5.6.0
```

Vérifiez ensuite :

```bash
npx tsc --version
```

Vous devriez voir quelque chose comme `Version 5.6.x` (et non `7.x`).

## Verrouiller la version pour éviter que ça se reproduise

Dans `package.json`, fixez explicitement une version majeure stable :

```json
{
  "devDependencies": {
    "typescript": "5.6.3"
  }
}
```

Évitez `^` ou `latest` pour ce package tant que l'écosystème (ts-jest, ESLint, etc.) n'aura pas officiellement migré vers TypeScript 7.

## Si vous voulez quand même utiliser TypeScript 7 (non recommandé pour l'instant)

Le message d'erreur vous donne la solution alternative : garder l'ancien compilateur accessible sous un autre nom, tout en utilisant le nouveau comme package principal.

```bash
npm install --save-dev @typescript/native@latest
npm install --save-dev @typescript/typescript6@latest
```

Puis dans `package.json`, créer un alias :

```json
{
  "devDependencies": {
    "typescript": "npm:@typescript/typescript6@^6.0.0"
  }
}
```

Mais je **ne recommande pas** cette approche pour votre cas — ts-jest et l'écosystème autour (types, plugins ESLint TypeScript...) ne sont pas encore garantis stables avec ce setup expérimental. Autant rester en 5.x pour l'instant, surtout que votre besoin (bundling + tests) est déjà bien couvert avec les outils actuels.

## Vérification finale

```bash
npm run typecheck
npm test
```

---

**Question :** avez-vous installé TypeScript récemment via `npm install typescript@latest` ou `npm install -D typescript` sans version précisée ? C'est probablement ce qui a tiré la version 7 automatiquement — bon réflexe pour la suite : toujours épingler une version majeure explicite pour les outils de compilation dans un projet.

### USER
J’aime bien l’idée des artifacts, mais ça semble inutilisable en conditions réelles. Actuellement, les utilisateurs consultent un catalogue et n’ont qu’à cliquer sur un lien pour que l’extension Tampermonkey comprenne automatiquement qu’il s’agit d’un lien pour télécharger un userscript (fichier user.js). L’extension installe donc automatiquement le userscript. Ce que tu proposes génére un artifact au format zip, pas pratique. As-tu une solution ?

### ASSISTANT
# Solution : GitHub Releases avec liens stables (sans zip)

Vous avez raison, `actions/upload-artifact` zippe tout et n'est pas adapté à la distribution finale. La bonne pratique pour Tampermonkey est d'utiliser les **GitHub Releases** avec des assets bruts, combinées à des **URLs stables** qui ne changent jamais, même entre les versions.

## Le principe clé : `releases/latest/download/`

GitHub fournit une URL spéciale qui pointe **toujours vers la dernière release**, peu importe son numéro de version :

```
https://github.com/{owner}/{repo}/releases/latest/download/{nom-du-fichier}
```

C'est exactement ce qu'il faut pour votre catalogue : un lien fixe à mettre une fois pour toutes, qui redirige automatiquement vers la bonne version.

## 1. Publier les fichiers bruts (pas de zip) sur une Release

On utilise l'action `softprops/action-gh-release`, qui attache les fichiers individuellement comme assets téléchargeables directement.

```bash
npm install --save-dev @actions/github  # optionnel, pas obligatoire ici
```

**.github/workflows/release.yml**
```yaml
name: Release UserScripts

on:
  push:
    tags:
      - 'v*'

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run typecheck
      - run: npm test

  release:
    needs: test
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run build

      - name: Créer la Release avec les .user.js en assets bruts
        uses: softprops/action-gh-release@v2
        with:
          files: dist/*.user.js
          generate_release_notes: true
```

Déclenchement en poussant un tag :
```bash
git tag v1.2.0
git push origin v1.2.0
```

Résultat : chaque fichier `dist/siteA.user.js` devient téléchargeable directement à :
```
https://github.com/VOUS/VOTRE_REPO/releases/latest/download/siteA.user.js
```

Pas de zip, pas de clic supplémentaire — Tampermonkey détecte immédiatement l'extension `.user.js`.

## 2. Activer l'auto-update Tampermonkey

Ajoutez ces deux métadonnées dans vos banners, pour que Tampermonkey vérifie périodiquement les mises à jour **sans que l'utilisateur ait à revenir sur le catalogue** :

**src/scripts/siteA.meta.js**
```js
module.exports = `// ==UserScript==
// @name         Site A - Extracteur de titres
// @namespace    http://tampermonkey.net/
// @version      1.2.0
// @description  Extrait et sauvegarde les titres du Site A
// @match        https://sitea.com/*
// @grant        GM_setValue
// @grant        GM_getValue
// @downloadURL  https://github.com/VOUS/VOTRE_REPO/releases/latest/download/siteA.user.js
// @updateURL    https://github.com/VOUS/VOTRE_REPO/releases/latest/download/siteA.user.js
// ==/UserScript==
`;
```

⚠️ Important : **le `@version` doit être incrémenté à chaque release**, sinon Tampermonkey ne détecte pas de changement disponible. Voir section 4 pour l'automatiser.

## 3. Lien dans votre catalogue

Votre page catalogue référence simplement :

```html
<a href="https://github.com/VOUS/VOTRE_REPO/releases/latest/download/siteA.user.js">
  Installer Site A
</a>
```

Un clic → Tampermonkey détecte l'en-tête `Content-Type` / l'extension `.user.js` → propose l'installation directement. Comportement identique à ce que vous avez déjà, mais sans dépendre d'un artifact CI temporaire (qui expire après 90 jours par défaut, contrairement aux Releases qui sont permanentes).

## 4. Automatiser le versioning (éviter l'oubli manuel)

Pour ne pas avoir à modifier `@version` à la main dans chaque `.meta.js`, on peut le synchroniser avec le tag Git au moment du build.

**esbuild.config.js** (ajustement)
```js
const version = process.env.RELEASE_VERSION || '0.0.0-dev';

function renderBanner(name) {
  const meta = require(`./src/scripts/${name}.meta.js`);
  return meta.replace('{{VERSION}}', version);
}
```

**src/scripts/siteA.meta.js**
```js
module.exports = `// ==UserScript==
// @name         Site A - Extracteur de titres
// @version      {{VERSION}}
// @match        https://sitea.com/*
// @downloadURL  https://github.com/VOUS/VOTRE_REPO/releases/latest/download/siteA.user.js
// @updateURL    https://github.com/VOUS/VOTRE_REPO/releases/latest/download/siteA.user.js
// ==/UserScript==
`;
```

**Dans le workflow**, on extrait la version depuis le tag Git :

```yaml
      - name: Build avec la version du tag
        run: npm run build
        env:
          RELEASE_VERSION: ${{ github.ref_name }}  # ex: "v1.2.0"
```

*(Pensez à retirer le préfixe `v` si besoin avec `${{ github.ref_name }}` → `sed 's/^v//'` dans un step shell, ou via un petit script Node.)*

## 5. Pipeline complet final

```
git tag v1.2.0 && git push origin v1.2.0
         ↓
GitHub Actions déclenché
         ↓
1. npm test (unitaires + e2e sur sources)
2. npm run build (esbuild génère dist/*.user.js avec la bonne version)
3. Publication Release avec fichiers bruts en assets
         ↓
Catalogue → lien stable inchangé → toujours la dernière version
Utilisateurs déjà installés → Tampermonkey auto-update via @updateURL
```

## Résumé comparatif

| Approche | Lien stable | Fichier brut | Auto-update | Expire |
|---|---|---|---|---|
| `actions/upload-artifact` | ❌ (change par run) | ❌ (zip) | ❌ | Oui (90j) |
| GitHub Releases (`softprops/action-gh-release`) | ✅ (`releases/latest/download/`) | ✅ | ✅ (via `@updateURL`) | Non |

---

**Question :** votre catalogue est-il une simple page HTML statique (éventuellement sur GitHub Pages), ou un système plus dynamique qui liste les scripts automatiquement (par exemple en interrogeant l'API GitHub Releases) ? Je peux vous montrer comment générer ce catalogue automatiquement à partir des métadonnées de vos scripts.

### USER
Super pour le point 4, mais je préferais le versioning actuel : date courante au format YYYY-MM-DD.

### ASSISTANT
# Versioning par date (YYYY-MM-DD) au lieu de tags Git

Bonne nouvelle : c'est même **plus simple** que l'approche par tag, car il n'y a plus besoin de gérer manuellement les numéros de version. La date est générée automatiquement à chaque run.

## 1. Changer le déclencheur du workflow

Comme la version n'est plus liée à un tag Git poussé manuellement, on déclenche plutôt sur un push vers `main` (ou en manuel).

**.github/workflows/release.yml**
```yaml
name: Release UserScripts

on:
  push:
    branches: [main]
  workflow_dispatch:  # permet aussi de déclencher manuellement depuis l'UI GitHub

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run typecheck
      - run: npm test

  release:
    needs: test
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v4

      - name: Générer la version (date du jour)
        id: version
        run: echo "value=$(date -u +'%Y-%m-%d')" >> "$GITHUB_OUTPUT"

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci

      - name: Build avec la version du jour
        run: npm run build
        env:
          RELEASE_VERSION: ${{ steps.version.outputs.value }}

      - name: Créer/mettre à jour la Release
        uses: softprops/action-gh-release@v2
        with:
          tag_name: ${{ steps.version.outputs.value }}
          files: dist/*.user.js
          generate_release_notes: true
```

## 2. Adapter le template de métadonnées

Aucun changement nécessaire par rapport à avant, `{{VERSION}}` recevra directement la date :

**src/scripts/siteA.meta.js**
```js
module.exports = `// ==UserScript==
// @name         Site A - Extracteur de titres
// @namespace    http://tampermonkey.net/
// @version      {{VERSION}}
// @description  Extrait et sauvegarde les titres du Site A
// @match        https://sitea.com/*
// @grant        GM_setValue
// @grant        GM_getValue
// @downloadURL  https://github.com/VOUS/VOTRE_REPO/releases/latest/download/siteA.user.js
// @updateURL    https://github.com/VOUS/VOTRE_REPO/releases/latest/download/siteA.user.js
// ==/UserScript==
`;
```

**esbuild.config.js** (inchangé)
```js
const version = process.env.RELEASE_VERSION || new Date().toISOString().slice(0, 10);

function renderBanner(name) {
  const meta = require(`./src/scripts/${name}.meta.js`);
  return meta.replace('{{VERSION}}', version);
}
```

Le fallback en local (`new Date().toISOString().slice(0, 10)`) permet d'avoir une version cohérente même en build local, sans variable d'environnement.

## 3. Point d'attention : Tampermonkey compare les versions comme des chaînes

Le format `YYYY-MM-DD` fonctionne bien car il est **lexicographiquement croissant** (`2025-01-15` < `2025-01-20`), donc Tampermonkey détecte correctement qu'une version plus récente est disponible.

⚠️ Cas limite : **deux releases le même jour** auront la même version (`2025-01-15` = `2025-01-15`), donc Tampermonkey ne détectera pas de mise à jour pour les utilisateurs déjà installés, même si le contenu du script a changé.

### Solution si plusieurs releases par jour sont possibles

Ajoutez un suffixe basé sur l'heure ou le numéro de run, uniquement en cas de besoin :

```yaml
      - name: Générer la version (date + heure si besoin)
        id: version
        run: echo "value=$(date -u +'%Y-%m-%d.%H%M')" >> "$GITHUB_OUTPUT"
```

Résultat : `2025-01-15.1432` — reste lisible tout en garantissant l'unicité et l'ordre croissant.

Si vous êtes sûr de ne publier **qu'une fois par jour maximum**, gardez le format simple `YYYY-MM-DD`.

## 4. Gestion des tags Git en doublon

Comme le tag correspond maintenant à la date, si vous relancez le workflow plusieurs fois le même jour, `action-gh-release` va **mettre à jour la Release existante** (même tag) plutôt que d'en créer une nouvelle — ce qui est le comportement souhaité, mais le tag Git restera pointé sur le premier commit du jour. Si cela vous gêne, la solution avec l'heure (`%H%M`) ci-dessus résout aussi ce point.

## Résumé du flux

```
Push sur main
      ↓
1. npm test (typecheck + unitaires + e2e)
      ↓
2. Génération de la version = date du jour (UTC)
      ↓
3. npm run build (injecte {{VERSION}} dans les banners)
      ↓
4. Publication/mise à jour Release taggée avec la date
      ↓
Catalogue → lien stable inchangé
Tampermonkey → auto-update détecté via @version incrémenté
```

---

**Question :** utilisez-vous un fuseau horaire spécifique pour vos releases (UTC par défaut dans GitHub Actions), ou préférez-vous que la date soit calculée dans un fuseau précis (ex: `Europe/Paris`) pour éviter les décalages de date selon l'heure de publication ?

### USER
Pourquoi ne pas générer la date/version directement dans le builder JS ?

### ASSISTANT
# Bonne idée : simplifier en générant la date directement dans esbuild.config.js

Vous avez raison, c'est plus logique. Actuellement la version est calculée dans le workflow (bash) puis injectée par variable d'environnement — c'est une étape intermédiaire inutile. Le builder peut très bien calculer sa propre date, ce qui simplifie le workflow et rend le comportement identique en local et en CI.

## 1. Génération de la date dans `esbuild.config.js`

```js
const esbuild = require('esbuild');
const fs = require('fs');
const path = require('path');

function getVersion() {
  const now = new Date();
  const yyyy = now.getUTCFullYear();
  const mm = String(now.getUTCMonth() + 1).padStart(2, '0');
  const dd = String(now.getUTCDate()).padStart(2, '0');
  return `${yyyy}-${mm}-${dd}`;
}

const version = getVersion();

const entryDir = 'src/scripts';
const entries = fs
  .readdirSync(entryDir)
  .filter((f) => f.endsWith('.user.ts'))
  .map((f) => path.basename(f, '.user.ts'));

function renderBanner(name) {
  const meta = require(path.resolve(`./${entryDir}/${name}.meta.js`));
  return meta.replace('{{VERSION}}', version);
}

async function buildAll() {
  for (const name of entries) {
    await esbuild.build({
      entryPoints: [`${entryDir}/${name}.user.ts`],
      bundle: true,
      outfile: `dist/${name}.user.js`,
      format: 'iife',
      target: 'es2020',
      banner: { js: renderBanner(name) },
      minify: false,
    });
    console.log(`✅ Build réussi : dist/${name}.user.js (v${version})`);
  }
}

buildAll().catch((err) => {
  console.error(err);
  process.exit(1);
});
```

Plus besoin de fallback `RELEASE_VERSION || ...` : une seule source de vérité, un seul comportement, que ce soit en local ou en CI.

## 2. Workflow simplifié

Le step bash de génération de version disparaît complètement.

**.github/workflows/release.yml**
```yaml
name: Release UserScripts

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run typecheck
      - run: npm test

  release:
    needs: test
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run build

      - name: Lire la version générée
        id: version
        run: |
          VERSION=$(grep -oP '@version\s+\K[\d-]+' dist/siteA.user.js)
          echo "value=$VERSION" >> "$GITHUB_OUTPUT"

      - name: Créer/mettre à jour la Release
        uses: softprops/action-gh-release@v2
        with:
          tag_name: ${{ steps.version.outputs.value }}
          files: dist/*.user.js
          generate_release_notes: true
```

Le seul bout un peu délicat : le tag Git de la Release doit rester cohérent avec la version injectée. On extrait donc la version **depuis le fichier généré** plutôt que de la recalculer côté bash (ce qui garantirait un décalage si le build et le step bash tournent à des secondes différentes autour de minuit — cas rarissime mais autant l'éviter proprement).

## 3. Gestion du fuseau horaire (si besoin)

Si UTC ne convient pas et que vous voulez la date en heure de Paris par exemple :

```js
function getVersion() {
  const formatter = new Intl.DateTimeFormat('en-CA', {
    timeZone: 'Europe/Paris',
    year: 'numeric',
    month: '2-digit',
    day: '2-digit',
  });
  return formatter.format(new Date()); // format "en-CA" = YYYY-MM-DD nativement
}
```

Le locale `en-CA` produit nativement le format `YYYY-MM-DD`, ce qui évite de reconstruire la chaîne manuellement.

## 4. Avantage supplémentaire : testable

Comme `getVersion()` est une fonction isolée, vous pouvez même l'exporter et la tester unitairement si besoin :

```js
// esbuild.config.js
module.exports = { getVersion }; // en plus du script exécuté directement
```

```ts
// __tests__/version.test.ts
const { getVersion } = require('../esbuild.config.js');

test('génère une date au format YYYY-MM-DD', () => {
  expect(getVersion()).toMatch(/^\d{4}-\d{2}-\d{2}$/);
});
```

## Résumé du gain

| Avant | Maintenant |
|---|---|
| Date calculée en bash dans le workflow | Date calculée en JS dans esbuild.config.js |
| Injection via variable d'environnement | Calcul direct, une seule source de vérité |
| Comportement différent local/CI (fallback nécessaire) | Comportement identique partout |
| Logique de date non testable facilement | Fonction isolée, testable avec Jest |

---

**Question :** voulez-vous que le suffixe horaire (`.HHMM`) pour gérer les multi-releases par jour soit ajouté dès maintenant dans `getVersion()`, ou préférez-vous rester sur le format simple `YYYY-MM-DD` pour l'instant et ajuster plus tard si le besoin se présente ?

### USER
Peux-tu avoir le worklow de build/release sur la branche main/master ?

### ASSISTANT
# Workflow complet déclenché sur `main` ou `master`

Voici le workflow adapté pour couvrir les deux conventions de nommage (utile si vous n'êtes pas encore sûr du nom de la branche par défaut, ou en cas de migration).

## `.github/workflows/release.yml`

```yaml
name: Build & Release UserScripts

on:
  push:
    branches: [main, master]
  workflow_dispatch:  # déclenchement manuel possible depuis l'onglet Actions

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout du code
        uses: actions/checkout@v4

      - name: Installer Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Installer les dépendances
        run: npm ci

      - name: Vérification des types
        run: npm run typecheck

      - name: Lancer les tests
        run: npm test

  release:
    needs: test
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - name: Checkout du code
        uses: actions/checkout@v4

      - name: Installer Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Installer les dépendances
        run: npm ci

      - name: Build des UserScripts
        run: npm run build

      - name: Lire la version générée
        id: version
        run: |
          VERSION=$(grep -oP '@version\s+\K[\d-]+' dist/siteA.user.js)
          echo "value=$VERSION" >> "$GITHUB_OUTPUT"

      - name: Créer/mettre à jour la Release
        uses: softprops/action-gh-release@v2
        with:
          tag_name: ${{ steps.version.outputs.value }}
          files: dist/*.user.js
          generate_release_notes: true
```

## Point d'attention : un seul job `test` déclenché sur les deux branches

Si votre repo n'a **qu'une seule** branche par défaut (soit `main`, soit `master`, pas les deux en usage simultané), le `push: branches: [main, master]` ne pose aucun souci : GitHub Actions ignore simplement les événements sur la branche qui n'existe pas.

## Extraction de version plus robuste (plusieurs scripts)

Le step `grep` actuel ne lit que `dist/siteA.user.js`. Si vous avez plusieurs scripts, mieux vaut extraire la version depuis n'importe quel fichier généré (ils partagent tous la même date) :

```yaml
      - name: Lire la version générée
        id: version
        run: |
          FIRST_FILE=$(ls dist/*.user.js | head -n 1)
          VERSION=$(grep -oP '@version\s+\K[\d-]+' "$FIRST_FILE")
          echo "value=$VERSION" >> "$GITHUB_OUTPUT"
```

## Éviter les runs multiples sur le même jour (optionnel)

Si plusieurs push arrivent sur `main`/`master` le même jour, chaque run va **mettre à jour la même Release** (même tag = même date), ce qui est cohérent. Pas d'action nécessaire ici, `action-gh-release` gère ça nativement en écrasant les assets existants.

---

**Question :** avez-vous vérifié quel est le nom exact de la branche par défaut de votre repo (visible dans Settings → Branches sur GitHub), pour être certain que le déclencheur correspond bien ? Je peux aussi simplifier le workflow en ne gardant que le bon nom si vous me le confirmez.

### USER
J’ai cette erreur : Error: ⚠️ GitHub Releases requires a tag

### ASSISTANT
# Cause probable : la version extraite est vide

L'erreur `GitHub Releases requires a tag` survient quand `tag_name` reçoit une chaîne vide. Cela signifie que le `grep` n'a rien trouvé dans le fichier généré — donc `VERSION=""`.

## Diagnostic rapide

Ajoutez un step de debug temporaire pour voir ce qui se passe réellement :

```yaml
      - name: Debug - vérifier le contenu du dist
        run: |
          ls -la dist/
          cat dist/siteA.user.js | head -n 15
```

Causes fréquentes :
1. Le dossier `dist/` est vide (le build a échoué silencieusement ou écrit ailleurs)
2. Le motif `grep -oP` ne correspond pas exactement au format généré (espaces, tabulations)
3. Le nom de fichier `siteA.user.js` ne correspond pas à ce qui est réellement généré

## Solution plus robuste : exporter la version depuis le build lui-même

Plutôt que de "deviner" la version en parsant le fichier généré avec `grep` (fragile), faites en sorte qu'**esbuild.config.js** écrive la version dans un fichier séparé et fiable.

### `esbuild.config.js` (ajout)

```js
const version = getVersion();

// ... build habituel ...

async function buildAll() {
  for (const name of entries) {
    await esbuild.build({
      entryPoints: [`${entryDir}/${name}.user.ts`],
      bundle: true,
      outfile: `dist/${name}.user.js`,
      format: 'iife',
      target: 'es2020',
      banner: { js: renderBanner(name) },
      minify: false,
    });
    console.log(`✅ Build réussi : dist/${name}.user.js (v${version})`);
  }

  // Écrit la version dans un fichier texte simple, fiable pour le CI
  fs.writeFileSync('dist/VERSION', version);
}

buildAll().catch((err) => {
  console.error(err);
  process.exit(1);
});
```

### Workflow simplifié et fiabilisé

```yaml
      - name: Build des UserScripts
        run: npm run build

      - name: Lire la version générée
        id: version
        run: |
          if [ ! -f dist/VERSION ]; then
            echo "❌ Fichier dist/VERSION introuvable"
            exit 1
          fi
          VERSION=$(cat dist/VERSION)
          if [ -z "$VERSION" ]; then
            echo "❌ Version vide"
            exit 1
          fi
          echo "Version détectée : $VERSION"
          echo "value=$VERSION" >> "$GITHUB_OUTPUT"

      - name: Créer/mettre à jour la Release
        uses: softprops/action-gh-release@v2
        with:
          tag_name: ${{ steps.version.outputs.value }}
          files: |
            dist/*.user.js
          generate_release_notes: true
```

**Important** : `dist/VERSION` doit être exclu du pattern `dist/*.user.js` de l'upload (c'est déjà le cas ici, car le glob ne matche que les `.user.js`).

## Avantages de cette approche

| Avant (grep sur bundle) | Maintenant (fichier VERSION) |
|---|---|
| Fragile (dépend du format exact du commentaire) | Fiable (source unique, texte brut) |
| Casse si le banner change de format | Indépendant du contenu du bundle |
| Difficile à déboguer | `cat dist/VERSION` suffit à vérifier |

## Vérification en local avant de retester en CI

```bash
npm run build
cat dist/VERSION
```

Vous devriez voir directement `2025-01-15` (ou la date du jour). Si ce fichier est vide ou absent en local, le problème vient de `esbuild.config.js` et pas du workflow.

---

**Question :** pouvez-vous me confirmer le résultat de `cat dist/VERSION` en local ? Ça permettra de savoir si le souci vient de la génération de version elle-même, ou seulement de l'extraction côté CI.

### USER
Il reste une erreur : Skip retry — your GitHub token/PAT does not have the required permission to create a release

### ASSISTANT
# Permissions insuffisantes pour créer une Release

## Cause

Le token `GITHUB_TOKEN` généré automatiquement par GitHub Actions n'a par défaut que des permissions **restreintes**, souvent en lecture seule sur `contents`. Or créer une Release nécessite `contents: write`.

Vous avez peut-être déjà le bloc `permissions` dans le job, mais il existe deux causes fréquentes qui l'empêchent de s'appliquer.

## Vérification 1 : la permission doit être sur le bon job

Le bloc `permissions` doit être présent au niveau du job **qui exécute l'action de release**, pas seulement en haut du fichier.

```yaml
jobs:
  release:
    needs: test
    runs-on: ubuntu-latest
    permissions:
      contents: write    # ← doit être ici, dans le job "release"
    steps:
      - uses: actions/checkout@v4
      # ...
```

Si vous l'aviez mis seulement au niveau du job `test`, ou en dehors de tout job, ça ne suffit pas.

## Vérification 2 : paramètre global du repo qui restreint les workflows

C'est la cause la **plus fréquente** de ce message précis. GitHub a un réglage au niveau du repo qui force les permissions en lecture seule, **peu importe** ce qui est écrit dans le YAML.

### À vérifier

1. Allez dans **Settings** → **Actions** → **General**
2. Descendez à la section **Workflow permissions**
3. Vérifiez que l'option sélectionnée est :

   ✅ **Read and write permissions**

   et non :

   ❌ Read repository contents permission (lecture seule)

4. Cliquez sur **Save** si vous changez ce réglage.

Ce paramètre a été rendu plus restrictif par défaut par GitHub sur les nouveaux repos depuis 2023 — c'est très probablement votre cas.

## Vérification 3 (si le repo appartient à une organisation)

Si votre repo est dans une **organisation** (pas un compte perso), il peut y avoir une politique **au niveau organisation** qui surcharge le réglage du repo :

1. Settings de l'**organisation** → **Actions** → **General**
2. Vérifiez **Workflow permissions** au niveau org également
3. Si l'org force "Read only", il faut soit :
   - demander à un admin d'assouplir la policy (au moins pour ce repo)
   - ou utiliser un **Personal Access Token (PAT)** dédié (voir alternative ci-dessous)

## Alternative si vous ne pouvez pas changer les réglages du repo/org

Créez un PAT avec la permission `contents: write`, stockez-le en secret, et utilisez-le à la place du token par défaut.

1. Créez un PAT (fine-grained token recommandé) : **Settings** → **Developer settings** → **Personal access tokens**
   - Scope minimal nécessaire : `contents: write` sur le repo concerné
2. Ajoutez-le comme secret du repo : **Settings** → **Secrets and variables** → **Actions** → `RELEASE_TOKEN`
3. Utilisez-le dans le workflow :

```yaml
      - name: Créer/mettre à jour la Release
        uses: softprops/action-gh-release@v2
        with:
          tag_name: ${{ steps.version.outputs.value }}
          files: dist/*.user.js
          generate_release_notes: true
        env:
          GITHUB_TOKEN: ${{ secrets.RELEASE_TOKEN }}
```

⚠️ Cette solution n'est nécessaire que si le réglage au niveau organisation vous bloque. Essayez d'abord la Vérification 2, qui résout le problème dans 90% des cas.

---

**Question :** votre repo est-il un dépôt personnel ou fait-il partie d'une organisation ? Ça permettra de savoir directement si le réglage à changer est au niveau repo (rapide) ou s'il faut passer par un admin d'organisation.

### USER
C’est OK. Serait-il possible d’extraire les metadata (headers) directement s’ils se trouvent en en-tête du script TS, plutôt que de devoir ajouter un fichier .meta.js ?

### ASSISTANT
# Oui, on peut extraire le header directement depuis le fichier `.user.ts`

C'est même l'approche la plus courante pour les UserScripts (le header `// ==UserScript==` est habituellement au sommet du fichier principal). On peut se débarrasser complètement des fichiers `.meta.js` en extrayant ce bloc par une regex simple, directement depuis le code source.

## 1. Structure simplifiée

```
src/scripts/
├── siteA.user.ts    ← header + logique, un seul fichier
└── siteB.user.ts
```

Plus de fichier `.meta.js` à maintenir en parallèle.

## 2. Le header directement dans le `.ts`

**src/scripts/siteA.user.ts**
```ts
// ==UserScript==
// @name         Site A - Extracteur de titres
// @namespace    http://tampermonkey.net/
// @version      {{VERSION}}
// @description  Extrait et sauvegarde les titres du Site A
// @match        https://sitea.com/*
// @grant        GM_setValue
// @grant        GM_getValue
// @downloadURL  https://github.com/VOUS/VOTRE_REPO/releases/latest/download/siteA.user.js
// @updateURL    https://github.com/VOUS/VOTRE_REPO/releases/latest/download/siteA.user.js
// ==/UserScript==

import { extraireTitre, ajouterBouton } from '../lib/dom-utils';
import { sauvegarder } from '../lib/storage';

export function init(): void {
  const titre = extraireTitre();
  sauvegarder('dernierTitre', titre);
  ajouterBouton('Cliquez ici');
}

if (typeof module === 'undefined') {
  init();
}
```

Le `{{VERSION}}` reste un simple texte dans un commentaire — TypeScript et `ts-jest` l'ignorent totalement, aucun impact sur les tests.

## 3. Extraction et injection dans `esbuild.config.js`

```js
const esbuild = require('esbuild');
const fs = require('fs');
const path = require('path');

const HEADER_REGEX = /\/\/ ==UserScript==[\s\S]*?\/\/ ==\/UserScript==/;

function getVersion() {
  const formatter = new Intl.DateTimeFormat('en-CA', {
    timeZone: 'UTC',
    year: 'numeric',
    month: '2-digit',
    day: '2-digit',
  });
  return formatter.format(new Date());
}

function extractHeader(filePath) {
  const source = fs.readFileSync(filePath, 'utf8');
  const match = source.match(HEADER_REGEX);
  if (!match) {
    throw new Error(`Aucun header UserScript trouvé dans ${filePath}`);
  }
  return match[0];
}

// Plugin esbuild : retire le header du bundle (il sera réinjecté via `banner`,
// avec la version déjà substituée, pour éviter toute duplication)
const stripHeaderPlugin = {
  name: 'strip-userscript-header',
  setup(build) {
    build.onLoad({ filter: /\.user\.ts$/ }, async (args) => {
      const source = await fs.promises.readFile(args.path, 'utf8');
      const stripped = source.replace(HEADER_REGEX, '');
      return { contents: stripped, loader: 'ts' };
    });
  },
};

const version = getVersion();
const entryDir = 'src/scripts';
const entries = fs
  .readdirSync(entryDir)
  .filter((f) => f.endsWith('.user.ts'))
  .map((f) => path.basename(f, '.user.ts'));

async function buildAll() {
  fs.mkdirSync('dist', { recursive: true });

  for (const name of entries) {
    const entryPath = `${entryDir}/${name}.user.ts`;
    const header = extractHeader(entryPath).replace('{{VERSION}}', version);

    await esbuild.build({
      entryPoints: [entryPath],
      bundle: true,
      outfile: `dist/${name}.user.js`,
      format: 'iife',
      target: 'es2020',
      banner: { js: header },
      plugins: [stripHeaderPlugin],
      minify: false,
    });

    console.log(`✅ Build réussi : dist/${name}.user.js (v${version})`);
  }

  fs.writeFileSync('dist/VERSION', version);
}

buildAll().catch((err) => {
  console.error(err);
  process.exit(1);
});
```

## 4. Ce qui change concrètement

| Avant | Maintenant |
|---|---|
| `siteA.user.ts` + `siteA.meta.js` | `siteA.user.ts` seul |
| Métadonnées dupliquées entre 2 fichiers | Une seule source de vérité |
| Risque d'oubli de mise à jour du `.meta.js` | Header visible directement dans le fichier principal |

## 5. Pourquoi passer par un plugin `onLoad` plutôt que de laisser le commentaire tel quel

Sans ce plugin, le header resterait dans le fichier source, mais **rien ne garantit** qu'esbuild le préserve tel quel dans le bundle final (les commentaires attachés à des `import` peuvent être supprimés lors du bundling, puisque les déclarations d'import n'existent plus dans le code généré). Le plugin :

1. **Extrait** le header brut via `extractHeader()` (utilisé pour le `banner`, avec `{{VERSION}}` remplacé)
2. **Retire** ce même bloc du contenu chargé par esbuild via `onLoad`, avant compilation

Résultat : le header apparaît **exactement une fois**, en haut du bundle, avec la bonne version — de façon déterministe, indépendamment du comportement interne d'esbuild sur les commentaires.

## 6. Validation en cas d'oubli du header

Si un fichier `.user.ts` n'a pas de bloc `// ==UserScript==`, le build échoue immédiatement avec un message clair :

```
Error: Aucun header UserScript trouvé dans src/scripts/siteC.user.ts
```

Plutôt qu'un fichier généré sans métadonnées (silencieux et dangereux, car Tampermonkey pourrait alors refuser d'installer le script ou l'installer sans configuration correcte).

## 7. Vérification en local

```bash
npm run build
head -n 12 dist/siteA.user.js
```

Vous devriez voir le header avec la version substituée, sans duplication.

---

**Question :** voulez-vous aussi que j'ajoute une petite validation supplémentaire vérifiant que les champs obligatoires (`@name`, `@match`, `@version`) sont bien présents dans chaque header, pour détecter des erreurs de copier-coller entre scripts avant même de lancer le build complet ?