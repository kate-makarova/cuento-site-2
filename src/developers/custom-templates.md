---
title: Custom Templates
nav_order: 4
---

<p class="docs-lead">Forum admins can replace the HTML template of a few key Angular components from the admin panel. A custom template is stored in the forum's database and compiled in the visitor's browser, so there is no build, no fork and no deploy. Each forum gets its own layout for key pages while every forum runs the same frontend.</p>

## How it works

Custom templates live in the `custom_templates` table, one row per saved version. At most one version per component is active (published).

**Delivery.** `index.html` loads the deferred script `/api/frontend-templates/runtime.js` before the app starts. The backend generates it from the forum's active templates as `window.__cuentoRuntimeTemplates = { "<key>": "<template>", ... };`. Each forum gets its own script, cached in memory and rebuilt only when a template is published or unpublished. It is served gzipped, with an ETag, and with `Cache-Control: public, max-age=60, stale-while-revalidate=86400`.

**Compilation.** If the forum has no custom templates, nothing extra is loaded. Otherwise the frontend loads the Angular compiler (`@angular/compiler`, about 170 KB gzipped, cached by the browser after the first visit). It then compiles each custom template as a subclass of the default component, with the default component's selector, class and imports. The header is compiled before the app starts. Every other template is compiled the first time its component appears, which takes a few dozen milliseconds per template.

**Fallback.** A template that fails to compile in the browser is logged to the console, and the default template is rendered instead. The page never breaks because of a bad template.

Because the custom template is compiled against the default component's class, it can use everything that class provides: its signals, inputs, outputs and methods. It can also use every component and directive the default imports, and nothing else.

## Save vs. Publish

The admin pages are at **Admin → Custom Templates**. Each component in the **Frontend Components** list has a **Versions** page and a **Default** view of its built-in template.

**Save** stores the template as a named version. The live site does not change. If you save over the version that is currently live, Cuento stores your changes as a new version and keeps the live one as it is.

**Publish** makes a version live. It deactivates the component's other versions in the same transaction. **Save and publish** in the editor does both in one step.

**Unpublish** (on the **Versions** page) turns the custom template off. Visitors get the default template again.

Visitors get a published or unpublished change on their next page load. A returning visitor may see the previous version for one more page load, because of `stale-while-revalidate`.

### What is checked on save

- **Syntax.** The editor compiles the template before saving it. A template with a syntax error is not saved, and the editor shows the compiler's message. Mistakes that only show up when the template renders, such as calling a method the component doesn't have, are not caught here. An unclosed {% raw %}`{{`{% endraw %} is not a syntax error either: it renders as plain text.
- **Sanitizing.** The backend sanitizes the template before storing it. Among other things, it removes `data-*` attributes and adds `rel="nofollow"` to links.

### Translations inside a custom template

Text in a custom template can keep its `i18n="@@id"` attributes, and it is then translated like the default. If you change the placeholders inside an `i18n` block, other languages silently show the template's own text instead of the translation. Keep the placeholders as they are in the default, or drop the `i18n` attribute.

## Available components

Each heading below gives the component's key, which is also its directory under `src/app/components/`.

### Header

Key: `header`

Overrides the site-wide header. Key bindings: `title()` (site name), `currentUser()`, `authService.isAuthenticated()`, and `headerPanelHtml()` (the widget panel rendered by the backend). Keep the `<div id="header-widget-panel" appRouterLinks [innerHTML]="headerPanelHtml()">` element so panel widgets keep working. Available child components: `app-navlinks`, `app-ulinks`, `app-notifications`.

### Category

Key: `category`

Overrides the category block on the main forum page. Receives a `category` input with `.name` and `.subforums[]`. Each subforum exposes its id, name, description, topic and post counts, unread indicator, and last-post metadata.

### Footer statistics

Key: `footer-statistics`

Overrides the stats block at the bottom of the page. Signals available: `board()` (full board settings and counts), `activeUsers()`, `activeGuests()`, `recentUsers()`, `recentCharacters()`, `recentMode()`. Call `setRecentMode(m)` to switch between the recent users and recent characters lists.

### Scene header

Key: `episode-header`

Overrides the header area on scene pages. Exposes the `episode` object (name, status, participating characters and masks, content rating), `customFields[]`, and a `getField(machineName)` helper for rendering individual fields. Guard with `@if (episode != null)`. Available child component: `app-field-display`.

### Character header

Key: `character-sheet-header`

Overrides the header on character sheet pages. Exposes the `character` object (name, avatar, status, factions, scene count), `customFields[]`, and `getField(machineName)`. The admin action methods (`acceptCharacter()`, `deactivateCharacter()` and others) and the `canSeeAdminBlock()` signal are available for showing moderation controls. Guard with `@if (character != null)`.

### Wanted character header

Key: `wanted-character-header`

Overrides the header on wanted character pages. Exposes `wantedCharacter` (name, status, claim state, factions, relations), `customFields[]`, and `getField(machineName)`. Guard with `@if (wantedCharacter != null)`.

### Wanted character card

Key: `wanted-character-card`

Overrides a single card in the wanted character list (card view). Exposes the full `wantedCharacter` object, `expanded` state, `canRevoke`, `isAuthenticated`, `fields[]`, and `getField(machineName)`. Use the `(expand)`, `(collapse)`, `(claim)` and `(revoke)` outputs for the card's actions.

## Making a new component overridable

A component becomes overridable in code, in both repositories. All forums get it with the next release.

**Frontend**

1. In the component's `.ts` file, move its imports into an exported constant and declare the component as overridable. The key must be the component's directory name:
   ```ts
   export const MY_WIDGET_IMPORTS = [RouterLink, FieldDisplayComponent];

   @Component({ selector: 'app-my-widget', imports: MY_WIDGET_IMPORTS, ... })
   export class MyWidgetComponent { ... }

   export const MY_WIDGET_OVERRIDABLE: OverridableComponent = {
     key: 'my-widget', base: MyWidgetComponent, imports: MY_WIDGET_IMPORTS,
   };
   ```
2. Render the forum's version instead of the default. `overridableComponent(MY_WIDGET_OVERRIDABLE)` returns the class to render.
   - A component with inputs or outputs gets a slot directive on an `ng-container`, like `category-slot.directive.ts`. Its `ngOnInit` calls `renderOverridable(vcr, component, inputs, outputs)`.
   - A component without inputs can use `NgComponentOutlet`, as the header and footer statistics do. `NgComponentOutlet` cannot bind outputs.
3. Add `MY_WIDGET_OVERRIDABLE` to the list in `src/app/services/component-template.service.ts`, which the admin editor uses to compile a template before saving it.
4. Add the component's directory to the `template-defaults` asset glob in `angular.json`, so the editor can show its default template.

**Backend**

5. Add an entry to `Services.FrontendComponents` in `src/Services/frontend_templates.go`, with the same key. Then add its description key to `locales/en.json` and `locales/ru.json`.

## Key files

| File | Purpose |
|---|---|
| `cuento-frontend/src/app/runtime-templates/runtime-templates.ts` | Reads `window.__cuentoRuntimeTemplates`, compiles templates, `renderOverridable` |
| `cuento-frontend/src/main.ts` | Loads the compiler and compiles the header before bootstrap |
| `cuento-frontend/src/app/components/*/*-slot.directive.ts` | Slot directives that render a component's forum version |
| `cuento-frontend/src/app/services/component-template.service.ts` | Default templates and the compile check for the admin editor |
| `cuento-backend/src/Services/frontend_templates.go` | Component registry, save and publish rules, the `runtime.js` cache |
| `cuento-backend/src/Controllers/frontend_template.go` | Admin endpoints and `GET /frontend-templates/runtime.js` |
