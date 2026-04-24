# AGENTS.md

## Project Overview

This is the **Camden B2B theme** for BigCommerce, built by Flair. It is a BigCommerce Stencil theme with custom B2B features (cart, shopping lists, quick-add by SKU, etc.).

**Key technologies**: Webpack 5, Babel, ESLint (Airbnb), SCSS, Karma + Jasmine + PhantomJS, Grunt.

---

## Build / Lint / Test Commands

### Webpack (primary build)

```bash
# Production build (outputs to assets/dist/)
npm run build

# Development build with source maps
npm run buildDev
```

### Grunt (full pipeline)

```bash
# Run all checks: ESLint, Karma tests, SCSS lint, SVG sprite
npx grunt

# Run individual tasks
npx grunt eslint
npx grunt karma
npx grunt scsslint
npx grunt svgstore
```

### Running a single test file

There is no built-in single-test command. To run one spec, you can use Karma's `--grep` option or temporarily move unwanted specs out of `assets/js/test-unit/`. The test runner is configured in `karma.conf.js`:
- Specs: `assets/js/**/*.spec.js`
- Framework: Jasmine + es6-shim
- Browser: PhantomJS
- Webpack config: `webpack.dev.js`

Example workaround using Karma CLI (requires karma CLI globally installed):

```bash
npx karma start karma.conf.js --single-run --grep "Collapsible"
```

Or run a single test inline in the spec file by temporarily wrapping with `fdescribe`.

### Lighthouse

```bash
npm run lighthouse -- $URL
```

---

## Code Style Guidelines

### JavaScript

**Linting**: ESLint with `eslint-config-airbnb`. Configuration is inline in `package.json` devDependencies. Key rules enforced:

- **No semicolons** (ASI style — rely on ASI, do not add semicolons)
- **No `var`** — use `const` or `let`
- **No `function` keyword** for declarations — use arrow functions or class methods
- **No `$.` jQuery globals without declaration** — jQuery is injected via Webpack `ProvidePlugin` (`$`, `jQuery`, `window.jQuery` are available globally)
- **Prefer named exports** over default exports for classes and constants; default exports for factory functions
- **Prefer template literals** over string concatenation
- **No `for...in` / `for...of` loops** without `hasOwnProperty` check (unless inheriting from `Object.prototype` is intentional)
- **No `arguments` object** — use rest parameters (`...args`)
- **No `console.log`** — use `console.error` or `console.warn` for intentional output; avoid in production code

**Import style** (ES modules):
```javascript
import _ from 'lodash';
import utils from '@bigcommerce/stencil-utils';
import collapsibleFactory from '../common/collapsible';
import { CollapsibleEvents } from '../common/collapsible';
```

**Module path separators**: Use forward slashes `/` in import paths (works cross-platform via Webpack).

**jQuery usage**: `$` is globally available. Wrap in `$()` for DOM queries:
```javascript
const $menu = $(selector);
```

**Factory pattern**: Components use a factory function pattern:
```javascript
const PLUGIN_KEY = 'menu';
export default function menuFactory(selector = `[data-${PLUGIN_KEY}]`) {
    const $menu = $(selector).eq(0);
    const instanceKey = `${PLUGIN_KEY}Instance`;
    const cached = $menu.data(instanceKey);
    if (cached instanceof Menu) return cached;
    const menu = new Menu($menu);
    $menu.data(instanceKey, menu);
    return menu;
}
```

**Event binding pattern**: Use `bindEvents` / `unbindEvents` with explicit `this` binding:
```javascript
this.onMenuClick = this.onMenuClick.bind(this);
// then
this.$menu.on('click', this.onMenuClick);
```

**Class structure**: Follow the pattern used in `modal.js`, `collapsible.js`:
- Constructor sets up state and calls `bindEvents()`
- Getters/setters for reactive properties
- `bindEvents()` / `unbindEvents()` for lifecycle management
- JSDoc comments for constructor params

**Switch statements**: Always include `default` case.

**Error handling**:
- API callbacks: check `err` first, throw or handle gracefully
- Use `swal()` (SweetAlert2) for user-facing error dialogs
- Do not use `alert()` — use `swal()` or `console.error`

---

### SCSS

**Linting**: `grunt-scss-lint` enforces [Scalastyle](https://sass-lang.com/guide) conventions. Key rules:

- **Use 4-space indentation** (not tabs)
- **No trailing whitespace**
- **One rule per line**
- **Use `//` comments for inline notes** (silent in CSS output); use `/* */` for block comments in file headers
- **Hex colors lowercase**: `#0071e3` not `#0071E3`
- **Prefer hex shorthand**: `#333` not `#333333`
- **Prefer variables for theme tokens**: defined in `assets/scss/settings/`

**SCSS structure**:
```
assets/scss/
  theme.scss           # Main entry point
  checkout.scss        # Checkout-specific styles
  optimized-checkout.scss
  maintenance.scss
  invoice.scss
  settings/            # Theme editor tokens
  tools/               # SCSS mixins and functions
  layouts/             # Layout-level styles
  components/          # Component styles (mostly Citadel/Foundation - do not modify)
  f/                   # Flair custom B2B styles (this is where custom SCSS goes)
```

**Custom SCSS**: All custom B2B styles live in `assets/scss/f/` (Flair) and `assets/scss/layouts/`. The files under `assets/scss/components/citadel`, `assets/scss/components/foundation`, and `assets/scss/components/vendor` are managed by BigCommerce Stencil — do not modify them.

**Import order in theme.scss**: Citadel node_modules first, then local overrides, then custom `f/` at the end.

---

### Templates (Handlebars / HTML)

**Path conventions**: Templates use BigCommerce Stencil conventions:
- `templates/layout/base.html` — base layout
- `templates/pages/` — page-level templates
- `templates/components/` — reusable component templates
- Use `{{lang 'key'}}` for i18n strings
- Use `{{json context}}` to pass data to JS

**Data attributes**: Prefer `data-*` attributes for JS hooks (e.g., `data-collapsible`, `data-cart-update`).

**Translation files**: `lang/en.json` (and fr variants) — add new strings here for i18n.

---

## Project Structure

```
assets/
  js/
    app.js                    # Webpack entry point + page router
    theme/
      global/                 # Global components (menu, modal, carousel, etc.)
      common/                 # Shared utilities (collapsible, faceted-search, etc.)
      product/                # Product page modules
      cart/                   # Cart page modules
      f/                      # Flair B2B custom modules
      *.js                    # Page-level managers (home.js, cart.js, etc.)
    test-unit/                # Jasmine specs mirroring theme/ structure
  scss/
    theme.scss               # Main SCSS entry
    f/                       # Custom Flair SCSS (maintainable)
    components/               # Citadel/Foundation (DO NOT EDIT)
    settings/                # Theme editor settings
  dist/                      # Webpack output (gitignored)
templates/
  layout/
  pages/
  components/
grunt/
  (no grunt/ folder — Gruntfile.js uses load-grunt-config with jitGrunt)
```

---

## Naming Conventions

| Asset | Convention | Example |
|---|---|---|
| JS classes | PascalCase | `class Menu`, `class Collapsible` |
| JS factory functions | camelCase + `Factory` suffix | `menuFactory`, `collapsibleFactory` |
| JS constants | SCREAMING_SNAKE_CASE | `PLUGIN_KEY`, `ModalEvents` |
| CSS classes | kebab-case | `navPages-list`, `modal-content` |
| SCSS partials | Leading underscore, kebab-case | `_modal.scss` |
| Data attributes | kebab-case, hyphenated | `data-cart-update` |
| Event names | dot-namespaced | `open.fndtn.reveal`, `click.collapsible` |
| Test files | `.spec.js` suffix | `collapsible.spec.js` |

---

## Important Notes

- **This is a commercial proprietary theme** (license: Proprietary, author: Flair). Do not distribute or reuse outside of client BigCommerce stores without permission.
- **`config.json` defines read-only files** — the `read_only_files` array lists SCSS directories managed by BigCommerce/Stencil that cannot be modified via the theme editor.
- **B2B custom code** lives exclusively in the `f/` directories (both JS and SCSS). When adding B2B features, place them there.
- **Webpack aliases** are defined in `webpack.common.js` for `jquery`, `jstree`, `lazysizes`, `nanobar`, `slick-carousel`, `svg-injector`, `sweetalert2`.
- **Dynamic imports** are used in `app.js` for code-splitting by page type.
- **Translations** are managed in `lang/en.json` and `lang/en-CA.json`. When adding user-facing strings, add them there.
- **Do not commit `node_modules/` or `assets/dist/`** — these are gitignored.
