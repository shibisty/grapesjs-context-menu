# grapesjs-context-menu

[![Patreon](https://c5.patreon.com/external/logo/become_a_patron_button.png)](https://www.patreon.com/cw/shibisty)

A GrapesJS plugin that adds a right-click context menu to the **canvas** and
to the **Layer Manager**, plus a clickable **hierarchy badge** over the
selected element.

Menu items:

| Item | What it does |
| --- | --- |
| Add element ▸ | Submenu with every Block Manager block, grouped by category. The block is appended **inside** the target component. Disabled for `droppable: false`. |
| Select parent / Select child | Moves the selection one level up / to the first selectable child. |
| Move up / Move down | Reorders the component among its siblings. |
| Move (drag) | Starts the same `tlb-move` command as the toolbar's "arrows" button: move the pointer, click to drop. |
| Duplicate | Runs `tlb-clone`. |
| Font ▸ | Only with [grapesjs-fonts](https://www.npmjs.com/package/grapesjs-fonts) 0.2+. Submenu with the fonts of the project (each in its own face, the current one checked). Applies to the **text selected** in the canvas (it is wrapped in a `<span>`), otherwise to the **whole element** (what the Style Manager edits for it). *Default font* removes the element's `font-family`, *More fonts…* opens the font browser. Works from the Layer Manager too. |
| View styles | Runs `viewStylesCommand`. Shown only when that command is registered. |
| Delete | Removes the component. Disabled for `removable: false`. |

Every item respects the component's `draggable`, `copyable`, `removable` and
`droppable` flags; impossible actions are shown disabled.

**Hierarchy badge** — a `Name ▾` pill sitting over the selected element.
Clicking it lists the element and all its ancestors up to `<body>`; picking one
selects it. A right-click *inside* the selected element keeps working with it,
so "pick an ancestor in the badge → right-click" is how you act on a wrapper
that is hard to click directly.

Keyboard: `↑`/`↓` move over enabled items, `→` opens "Add element" / "Font", `←`/`Esc`
close the submenu, `Enter` activates, `Esc` closes the menu.

## Installation

```bash
npm install grapesjs-context-menu
```

```js
import grapesjs from 'grapesjs';
import contextMenu from 'grapesjs-context-menu';

grapesjs.init({
  container: '#gjs',
  plugins: [contextMenu],
  pluginsOpts: {
    [contextMenu]: {
      /* options */
    },
  },
});
```

Or pass the options with a wrapper function:

```js
plugins: [(editor) => contextMenu(editor, { blocks: ['text', 'image'] })];
```

### Without a bundler

The UMD build registers the global `grapesjsContextMenu` (an object with the
plugin as `default`, like the ES module):

```html
<link rel="stylesheet" href="https://unpkg.com/grapesjs/dist/css/grapes.min.css" />
<script src="https://unpkg.com/grapesjs"></script>
<script src="https://unpkg.com/grapesjs-context-menu/dist/grapesjs-context-menu.umd.cjs"></script>
<script>
  grapesjs.init({
    container: '#gjs',
    plugins: [grapesjsContextMenu.default],
  });
</script>
```

The plugin can also be applied to an editor that is already running:
`grapesjsContextMenu.default(editor, { ... })`.

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `blocks` | `string[] \| null` | `null` | Block ids shown in "Add element". `null` = all blocks. |
| `canvasMenu` | `boolean` | `true` | Right-click menu inside the canvas. |
| `layersMenu` | `boolean` | `true` | Right-click menu on Layer Manager rows (wherever the Layer Manager is rendered). |
| `hierarchyBadge` | `boolean` | `true` | The `Name ▾` badge over the selected element. |
| `fontsMenu` | `boolean` | `true` | The "Font" submenu when grapesjs-fonts is installed (found as `editor.Fonts`, no dependency). |
| `viewStylesCommand` | `string \| null` | `'layers-sidebar:show-styles'` | Command run by "View styles". The item is hidden while the command isn't registered; `null` hides it for good. |
| `labels` | `Partial<ContextMenuLabels>` | `{}` | Text overrides, see below. |
| `injectCss` | `boolean` | `true` | Inject the plugin CSS. Turn off to ship your own styles (classes are prefixed with `gjs-cm-`). |
| `extendMenu` | `(items, ctx) => items` | — | Change the item list before rendering: reorder, remove, add your own items. |

### Custom items

```js
contextMenu(editor, {
  extendMenu: (items, { component }) => [
    ...items.filter((item) => item.id !== 'move'),
    {
      id: 'log',
      icon: '★',
      label: 'Log to console',
      separator: true, // line above the item
      disabled: !component.parent(),
      tooltip: component.parent() ? undefined : 'Not available for the page body', // plain text, shown on hover
      run: ({ component, editor, source }) => console.log(source, component.toHTML()),
    },
  ],
});
```

Built-in item ids: `add`, `parent`, `child`, `up`, `down`, `move`, `clone`,
`styles`, `delete`.

### Items from other plugins

A plugin can add its own items without touching the menu options: listen to
`context-menu:items` and push items with a `run` function. They are shown
before *Delete*; `extendMenu` still runs last, so the site keeps the final
word. grapesjs-pages adds *Edit component* / *Detach from component* on its
linked components and *Save as component* on everything else this way.

```js
editor.on('context-menu:items', ({ items, ctx }) => {
  if (ctx.component.is('image')) {
    items.push({ id: 'crop', icon: '✂', label: 'Crop', separator: true, run: ({ component }) => crop(component) });
  }
});
```

### Translations

Labels come from the editor's `I18n` module under the `contextMenu.*` keys.
The plugin ships translations for every language GrapesJS core itself ships
(`grapesjs/locale`): `ar`, `bs`, `ca`, `de`, `el`, `en`, `es`, `fa`, `fr`,
`he`, `id`, `it`, `ko`, `nb`, `nl`, `pl`, `pt`, `ru`, `se` (Swedish — the
core's historical code), `tr`, `vi`, `zh` — plus Ukrainian (`uk`).

Nothing has to be configured: GrapesJS picks the locale from the browser
language (`i18n.detectLocale`, on by default) or from `i18n: { locale: 'de' }`
in the config, and falls back to English for other languages. The list is
exported as `SUPPORTED_LOCALES`, the messages as `locales`.

Add another language or change a phrase the GrapesJS way — after the plugin
is loaded, since the later `addMessages()` call wins:

```js
editor.onReady(() => {
  editor.I18n.addMessages({
    ja: {
      contextMenu: {
        add: '要素を追加',
        delete: '削除',
        // ...
      },
    },
  });
});
```

The `labels` option wins over `I18n` and is the quickest way to override a
single text. Keys: `add`, `noBlocks`, `selectParent`, `selectChild`, `moveUp`,
`moveDown`, `move`, `clone`, `viewStyles`, `delete`, `hierarchyTitle`, `font`,
`fontSelection`, `fontElement`, `noFonts`, `fontDefault`, `fontMore`.

## Events

| Event | Payload |
| --- | --- |
| `context-menu:open` | `{ component, source }` — `source` is `'canvas'` or `'layers'` |
| `context-menu:action` | `{ id, component, source }`; for "Add element" also `added` (the new component) and `block` (block id); for "Font" also `family` (`null` = default) and `selection` (applied to selected text) |
| `context-menu:close` | `{ component }` |
| `context-menu:items` | `{ items, ctx }` — fired while the menu is built; push your items (with `run`) into `items` |

```js
editor.on('context-menu:action', ({ id, component }) => { /* ... */ });
```

## API

```js
import { getContextMenu } from 'grapesjs-context-menu';

const menu = getContextMenu(editor);
menu.open(x, y, editor.getSelected()); // viewport coordinates of the host page
menu.open(x, y, component, 'canvas', range); // with a text Range: "Font" applies to it
menu.close();
menu.isOpen;
menu.destroy(); // remove every listener and element of the plugin
```

The plugin cleans up after `editor.destroy()` by itself.

## Compatibility

GrapesJS `>=0.21 <1.0`. Tested against 0.21.13.

## Development

```bash
npm install
npm run dev        # playground: index.html with the plugin from src/
npm test           # vitest + jsdom, a real GrapesJS editor per test
npm run typecheck  # src and tests
npm run build      # dist/: ES module, UMD, .d.ts
```


## Using it by name and changing options in the editor

This plugin follows the plugin contract of grapesjs-plugins-manager (its `docs/plugin-contract.md`): with the UMD bundle on the page it registers itself as `grapesjs-context-menu`, so it can be listed like an official plugin —

```js
grapesjs.init({
  plugins: ['grapesjs-context-menu'],
  pluginsOpts: { 'grapesjs-context-menu': { /* options */ } },
});
```

— and grapesjs-plugins-manager shows a form of its options (⚙ in the plugin list). The plugin function carries `meta` (id, version, option schema).

## More GrapesJS plugins of this family

They work together in one editor; take any of them on their own or all at once:

<!-- family:start — generated by `node repos.mjs readme` -->

| Plugin | What it does | Links |
| --- | --- | --- |
| **[grapesjs-plugins-manager](https://www.npmjs.com/package/grapesjs-plugins-manager)** | Switches plugins on/off, installs plugins from zip archives, edits plugin options live. | [npm](https://www.npmjs.com/package/grapesjs-plugins-manager) · [JSR](https://jsr.io/@shibisty/grapesjs-plugins-manager) · [GitHub](https://github.com/shibisty/grapesjs-plugins-manager) |
| **[grapesjs-sidebar-tools](https://www.npmjs.com/package/grapesjs-sidebar-tools)** | Dockable panels (Styles, Settings, Layers, Blocks, other plugins' views), device bar with size and zoom, document workspace with tabs. | [npm](https://www.npmjs.com/package/grapesjs-sidebar-tools) · [JSR](https://jsr.io/@shibisty/grapesjs-sidebar-tools) · [GitHub](https://github.com/shibisty/grapesjs-sidebar-tools) |
| **[grapesjs-site-pages](https://www.npmjs.com/package/grapesjs-site-pages)** | Pages, layouts, templates and linked components; per-page undo, copy/paste between pages, ZIP export/import, local storage or a REST server. | [npm](https://www.npmjs.com/package/grapesjs-site-pages) · [JSR](https://jsr.io/@shibisty/grapesjs-site-pages) · [GitHub](https://github.com/shibisty/grapesjs-pages) |
| **[grapesjs-blueprints](https://www.npmjs.com/package/grapesjs-blueprints)** | Visual scripts (node graphs compiled to plain JS), JavaScript and CSS of the site, CDN libraries. | [npm](https://www.npmjs.com/package/grapesjs-blueprints) · [JSR](https://jsr.io/@shibisty/grapesjs-blueprints) · [GitHub](https://github.com/shibisty/grapesjs-blueprints) |
| **[grapesjs-storage](https://www.npmjs.com/package/grapesjs-storage)** | Custom fields: templates of typed fields and the content records that fill them. | [npm](https://www.npmjs.com/package/grapesjs-storage) · [JSR](https://jsr.io/@shibisty/grapesjs-storage) · [GitHub](https://github.com/shibisty/grapesjs-storage) |
| **[grapesjs-forms](https://www.npmjs.com/package/grapesjs-forms)** | A form editor of its own; forms styled by the site's CSS, submissions to a REST API. | [npm](https://www.npmjs.com/package/grapesjs-forms) · [JSR](https://jsr.io/@shibisty/grapesjs-forms) · [GitHub](https://github.com/shibisty/grapesjs-forms) |
| **[grapesjs-fonts](https://www.npmjs.com/package/grapesjs-fonts)** | Fonts from Google Fonts, Fontshare, Fontsource and Bunny Fonts (Style Manager, text toolbar). | [npm](https://www.npmjs.com/package/grapesjs-fonts) · [JSR](https://jsr.io/@shibisty/grapesjs-fonts) · [GitHub](https://github.com/shibisty/grapesjs-fonts) |
| **[grapesjs-cloud-assets](https://www.npmjs.com/package/grapesjs-cloud-assets)** | Media from Dropbox, Google Drive, OneDrive, Box and S3-compatible storages. | [npm](https://www.npmjs.com/package/grapesjs-cloud-assets) · [JSR](https://jsr.io/@shibisty/grapesjs-cloud-assets) · [GitHub](https://github.com/shibisty/grapes-cloud) |
| **[grapesjs-darkreader](https://www.npmjs.com/package/grapesjs-darkreader)** | A generated dark or light theme of the site (Dark Reader), a theme toggle for visitors. | [npm](https://www.npmjs.com/package/grapesjs-darkreader) · [JSR](https://jsr.io/@shibisty/grapesjs-darkreader) · [GitHub](https://github.com/shibisty/grapesjs-darkreader) |
| **grapesjs-context-menu** (this one) | Right-click menu in the canvas and the Layer Manager, clickable hierarchy badge. | [npm](https://www.npmjs.com/package/grapesjs-context-menu) · [JSR](https://jsr.io/@shibisty/grapesjs-context-menu) · [GitHub](https://github.com/shibisty/grapesjs-context-menu) |
| **[grapesjs-export-jsx](https://www.npmjs.com/package/grapesjs-export-jsx)** | Exports the page as a React component (JSX + CSS). | [npm](https://www.npmjs.com/package/grapesjs-export-jsx) · [JSR](https://jsr.io/@shibisty/grapesjs-export-jsx) · [GitHub](https://github.com/shibisty/grapesjs-react) |
| **[grapesjs-ruler](https://www.npmjs.com/package/grapesjs-ruler)** | Rulers around the canvas, crosshair, draggable guides. | [npm](https://www.npmjs.com/package/grapesjs-ruler) · [JSR](https://jsr.io/@shibisty/grapesjs-ruler) · [GitHub](https://github.com/shibisty/grapesjs-ruler) |
| **[grapesjs-accessibility](https://www.npmjs.com/package/grapesjs-accessibility)** | the All in One Accessibility® widget | [npm](https://www.npmjs.com/package/grapesjs-accessibility) · [JSR](https://jsr.io/@shibisty/grapesjs-accessibility) · [GitHub](https://github.com/shibisty/grapesjs-accessibility) |
| **[grapesjs-co2](https://www.npmjs.com/package/grapesjs-co2)** | a carbon footprint badge for the sites you build | [npm](https://www.npmjs.com/package/grapesjs-co2) · [JSR](https://jsr.io/@shibisty/grapesjs-co2) |

Built on them: **[luna-studio](https://github.com/shibisty/luna-studio)** — the site editor with all these plugins as a local app: a site kept as a folder at localhost, archive export, editing a Luna dashboard's site directly; with an MCP server, so Claude can build the site in the editor.

<!-- family:end -->

## License

MIT

[![Patreon](https://c5.patreon.com/external/logo/become_a_patron_button.png)](https://www.patreon.com/cw/shibisty)

If this project helps you, consider supporting its development on Patreon ❤️
