---
name: arg-apps
version: "2.19.1"
description: Build React previews and arg-apps in Arg. Covers live .tsx/.jsx apps with relative workspace modules, @arg/ui, native app chrome, @arg-ai/sdk, versioned npm imports, plus self-contained .html apps using @arg-ai/sdk for files, identity, and Actions, the .app launcher every finished app needs to appear in Apps, be pinned, and register as the editor of a file type, apps several people use where some edit and others only view (roles as Arg folder access, not a request gate), responsive layout and safe areas for the full-screen iOS and Android web views, HyperFrames .html motion-graphic compositions that play in the editor and render into .video timelines, and maintaining legacy .server files (deprecated; new apps use @arg-ai/sdk or a Site).
---

# React previews and arg-apps (`.tsx`, `.jsx`, `.html`, `.htm`)

Use `.tsx` or `.jsx` for a React component, UI prototype, or small app that benefits from modules and npm packages. The editor compiles the unsaved source and runs the result only on the file's isolated `sitearg.com` preview origin.

Every React preview must export one component as its default export:

```tsx
import { Button, Card } from "@arg/ui";
import { useState } from "react";

export default function Welcome() {
  const [welcomed, setWelcomed] = useState(false);

  return (
    <Card>
      <h1>Welcome</h1>
      <p>{welcomed ? "Hello!" : "This component renders live in Arg."}</p>
      <Button onClick={() => setWelcomed(true)}>Say hello</Button>
    </Card>
  );
}
```

React previews support:

- Relative imports from workspace `.tsx`, `.ts`, `.jsx`, `.js`, `.json`, and `.css` files. Resolution is relative to the importing file and supports extension and `index.*` fallback.
- Workspace fonts and images referenced from an imported stylesheet's `url()`, such as `@font-face { src: url(fonts/Inter.woff2) }` or `background: url("../img/hero.png")`. As in any stylesheet, a `url()` without a scheme is relative to the `.css` file (a leading `/` means the workspace root), so `fonts/x.ttf` and `./fonts/x.ttf` are the same file. The preview inlines each one as a data: URL (up to 4 MB per file, 16 MB in total); `https:`, `data:`, and `#fragment` URLs are left for the browser to load.
- `@arg/ui`, the same component package Arg uses internally, bundled with standalone theme styles for the isolated preview.
- `@arg-ai/sdk`, the typed SDK for Action discovery, schema reflection, execution, and run history.
- Bare npm imports when the package has an exact version in the nearest workspace `package.json`. React and React DOM are pinned by the editor. A versioned `https://esm.sh/package@version` import is also accepted.

Static workspace JSON uses a normal default import in both `.tsx` and `.jsx`:

```tsx
import runs from "./data/runs.json";

export default function RunCount() {
  return <p>{runs.length} runs</p>;
}
```

Named and namespace imports work too, and an imported module may be up to 100 MB, so a real dataset can be bundled rather than fetched.

Use `fs.readJSON()` plus `fs.watch()` when data changes must update the mounted app without rebuilding it. A static workspace import is part of the bundle, so changing that imported file rebuilds and restarts the preview.

```tsx
import { fs } from "@arg-ai/sdk";
import { useEffect, useState } from "react";

export default function LiveRunCount() {
  const [runs, setRuns] = useState([]);

  useEffect(() => {
    let active = true;
    const refresh = async () => {
      const next = await fs.readJSON("./data/runs.json", { fresh: true });
      if (active) setRuns(next);
    };
    // emitInitial runs the first read from the watcher itself, after its baseline stat.
    const stop = fs.watch("./data/runs.json", refresh, { emitInitial: true });
    return () => {
      active = false;
      stop();
    };
  }, []);

  return <p>{runs.length} runs</p>;
}
```

The watcher is format-agnostic. Re-read JSON with `readJSON`, CSV/YAML/XML/text with `read`, Excel and other binary data with `readBytes`, or rerun `arg.db.query` for SQLite. Always request `{ fresh: true }` in the callback and return the watcher's stop function from the effect. Pass `{ emitInitial: true }` and do the first read in the callback rather than reading first and starting the watch afterwards: the watcher takes its first stat as the baseline, so a write that lands between a separate read and that stat (an automation, an agent, a teammate) is never reported and the app stays stale until the next write. In app previews a watch polls a fresh stat every 2500 ms by default; `intervalMs` can lower that to 1000 ms, and smaller values are raised to 1000 ms rather than rejected. This updates only React state; it does not reload the document or reset unrelated component state.

On web and desktop, after a workspace `.tsx`/`.jsx` or `.html`/`.htm` app has been shown, switching to another tab or the Files browser keeps that app runtime mounted and backgrounded; returning reveals the same component/DOM state and watcher session. Closing the tab still tears it down, so persist durable state in workspace files rather than relying on the retained runtime.

While an app is backgrounded, Arg revokes its Actions bridge without replacing the document. Filesystem watches and in-memory UI state stay live, but hidden code cannot start billable Actions; returning restores the unchanged runtime and its eligible session grant.

React previews use the typed `@arg-ai/sdk` module for Action discovery, schema reflection, execution, and run history. It delegates to the same isolated Action bridge used by HTML; it does not fetch directly or expose a token. The viewer must explicitly click **Allow Actions** for the current file session before a call succeeds. The grant is separate from filesystem access because Actions are workspace-wide and may spend credits or use the viewer's connected services.

```tsx
import { actions } from "@arg-ai/sdk";

export default function GenerateButton() {
  async function generate() {
    await actions.ready;
    const schema = await actions.schema("image_generate");
    console.log(schema.inputSchema);
    const run = await actions.run("image_generate", {
      prompt: "A red bicycle on a beach at sunset",
      output_path: "/images/bicycle.png",
    });
    if (run.status === "queued" || run.status === "running") {
      console.log(await actions.getRun(run.runId));
    }
  }
  return <button onClick={generate}>Generate</button>;
}
```

The TSX/JSX editor supplies autocomplete and diagnostics for the package and browser contract. Action ids and per-action inputs remain registry-driven: use `list()`, `schema()`, and `describe()` rather than guessing, and expect the backend to validate the input against the current Action schema.

For an app that uses the viewer's connected account, call
`actions.run("integration_connections_list", { provider: "github" })` at runtime. Its sync
`output` contains `{ connections, next_offset }`, with each account's `id`, `provider`, `label`,
`is_owner`, `access_mode`, and stored scopes. The listing includes accounts the viewer owns,
accounts shared with them, and accounts open to the current workspace's organization. Follow
non-null `next_offset` values by passing `offset`, including after an empty page; `limit`
defaults to 50 and caps at 100. Show a picker when several accounts match, and pass its selected
`id` as the integration action's `connection` input. Never hardcode the author's connection id
or save it as a shared app default. Add `owned_only: true` for generic `<provider>_api_request`
actions, which currently refuse shared accounts; dedicated integration actions accept them.
HTML uses the same call through `actions`. See `arg-actions` for the full contract.

The viewer's MCP connectors are Actions too, so a dashboard can read live data straight from
them: `actions.run("mcp__<connector>__<tool>", input)` runs that tool as the viewer, and
`run.output.data` is its JSON. `actions.list({ backend: "mcp" })` lists the tools the viewer
has switched on for this workspace. See "MCP connector tools" in `arg-actions`.

### Arg UI components

`@arg/ui` exports Arg's exact shared `Button`, `IconButton`, `Card`, `FormInput` (`Input` is an alias), `FormTextarea` (`Textarea` is an alias), `KeyboardShortcut`, `Dropdown`, and `ContextMenu` primitives. The preview supplies the active Arg theme as `light`, `focus`, or `dark`; `focus` is the fallback when no explicit theme is present. `Button` and `IconButton` shrink slightly while pressed; pass `static` to one that should stay still, such as a button inside a dense toolbar row.

Existing previews may also import the legacy `Badge`, `Heading`, `Text`, `Stack`, `CardHeader`, `CardTitle`, `CardDescription`, `CardContent`, and `CardFooter` layout helpers. They remain available for compatibility, but new previews should prefer semantic HTML composed with the exact shared primitives above.

Use `Dropdown` for a controlled select. Its API matches Arg's picker: `options` contain `value`, `label`, and optional `description`, `icon` or `pinned`; `triggerVariant` accepts `"default"`, `"field"`, or `"ghost"`; and `order` accepts `"as-given"` (the default) or `"alphabetical"`. Pass `order="alphabetical"` for a list of names such as people, projects or files, and mark a leading "All" or "None" option `pinned: true` to keep it first; keep `"as-given"` for a designed sequence such as sizes or steps. A menu with more than 8 options gets a filter input automatically; `searchable` forces one on or off. `compareLabels(a, b)` from `@arg/ui` is the same comparison for sorting your own lists.

```tsx
import { Dropdown } from "@arg/ui";
import { useState } from "react";

const options = [
  { value: "comfortable", label: "Comfortable" },
  { value: "compact", label: "Compact", description: "Fit more rows on screen" },
];

export default function DensityPicker() {
  const [density, setDensity] = useState("comfortable");
  return (
    <Dropdown
      options={options}
      value={density}
      onChange={setDensity}
      triggerVariant="field"
      searchable
    />
  );
}
```

`ContextMenu` is rendered only while a right-click anchor exists. Pass viewport coordinates in `position`, clear the anchor in `onClose`, and build `items` from `item`, `separator`, `header`, `checkbox`, `submenu`, or `stepper` entries.

```tsx
import { ContextMenu } from "@arg/ui";
import { useState } from "react";

export default function ContextMenuExample() {
  const [menu, setMenu] = useState<{ x: number; y: number } | null>(null);
  const [pinned, setPinned] = useState(false);

  return (
    <div
      onContextMenu={(event) => {
        event.preventDefault();
        setMenu({ x: event.clientX, y: event.clientY });
      }}
    >
      Right-click here
      {menu ? (
        <ContextMenu
          position={menu}
          ariaLabel="Item actions"
          onClose={() => setMenu(null)}
          items={[
            { kind: "item", id: "open", label: "Open", onClick: () => {} },
            {
              kind: "checkbox",
              id: "pin",
              label: "Pin",
              checked: pinned,
              onClick: () => setPinned((value) => !value),
            },
            { kind: "separator", id: "divider" },
            {
              kind: "item",
              id: "delete",
              label: "Delete",
              danger: true,
              onClick: () => {},
            },
          ]}
        />
      ) : null}
    </div>
  );
}
```

### Native app chrome

An HTML, TSX, or JSX app can describe controls that Arg renders outside the sandbox with its native editor chrome:

- `leftToolbar` for tool groups in the collapsible left palette
- `inspector` for the currently selected object's properties in the floating right panel
- `bottomToolbar` for compact canvas actions in the floating bottom bar

Lay tools out the way Arg's own editors do. `leftToolbar` renders as the floating tool dock, which the user can pin to the left, right or bottom of the canvas. Start it with a `pointer` group (Select, Pan), then one group per family of tools that add to or edit the document (shapes, drawing, inserts). A group of three or more tools folds into a single dock entry that opens the family as a flyout and shows the active tool, so group by family rather than putting every tool in one group. Zoom is Arg's own control, in the canvas's bottom-right corner. Keep `bottomToolbar` for canvas actions such as undo and redo.

Declarations are data, not React nodes or authored HTML. Keep the app's own state authoritative: when a tool or property event changes state, register an updated declaration so active tools and displayed values stay current. The host coalesces rapid updates to the latest declaration per registration on its next frame. Set `inspector: null` when nothing is selected. IDs must be stable ASCII identifiers; labels are user-facing strings.

One document may keep up to 16 simultaneous registrations. Prefer one registration per app or independently mounted feature, update its handle as state changes, and dispose it when the owning feature unmounts.

In React, use `useAppChrome` from `@arg/ui`:

```tsx
import { useAppChrome, type AppChromeRegistration } from "@arg/ui";
import { useMemo, useState } from "react";

interface Selection {
  id: string;
  fill: string;
  opacity: number;
}

export default function Diagram() {
  const [tool, setTool] = useState("select");
  const [selected, setSelected] = useState<Selection | null>({
    id: "box-1",
    fill: "#3366FF",
    opacity: 80,
  });

  const chrome = useMemo<AppChromeRegistration>(
    () => ({
      leftToolbar: {
        title: "Diagram tools",
        groups: [
          {
            id: "pointer",
            label: "Pointer",
            tools: [
              { id: "select", label: "Select", icon: "mouse-pointer", active: tool === "select" },
            ],
          },
          {
            id: "draw",
            label: "Draw",
            tools: [
              {
                id: "rectangle",
                label: "Rectangle",
                icon: "square",
                shortcut: "R",
                active: tool === "rectangle",
              },
            ],
          },
        ],
      },
      inspector: selected
        ? {
            title: "Rectangle",
            subtitle: selected.id,
            sections: [
              {
                id: "appearance",
                label: "Appearance",
                properties: [
                  { id: "fill", label: "Fill", type: "color", value: selected.fill },
                  {
                    id: "opacity",
                    label: "Opacity",
                    type: "range",
                    value: selected.opacity,
                    min: 0,
                    max: 100,
                    unit: "%",
                  },
                ],
              },
            ],
          }
        : null,
      bottomToolbar: {
        groups: [
          {
            id: "history",
            tools: [
              { id: "undo", label: "Undo", icon: "undo" },
              { id: "redo", label: "Redo", icon: "redo" },
            ],
          },
        ],
      },
    }),
    [selected, tool],
  );

  useAppChrome(chrome, {
    onTool: ({ toolId }) => {
      if (toolId === "select" || toolId === "rectangle") setTool(toolId);
      // Handle undo and redo against the app's own history here.
    },
    onPropertyChange: ({ propertyId, value }) => {
      if (propertyId === "fill" && typeof value === "string") {
        setSelected((item) => (item ? { ...item, fill: value } : item));
      }
      if (propertyId === "opacity" && typeof value === "number") {
        setSelected((item) => (item ? { ...item, opacity: value } : item));
      }
    },
    onInspectorDismiss: () => setSelected(null),
  });

  return <main>{/* App canvas */}</main>;
}
```

Property types are `text`, `number`, `range`, `boolean`, `select`, `color`, and `readonly`. A select property carries `options: [{ value, label }]`; number and range properties can carry `min`, `max`, `step`, and `unit`. Tools can carry `icon`, `shortcut`, `active`, `disabled`, and `danger`. Supported icon names are `arrow-left`, `arrow-right`, `box`, `check`, `circle`, `copy`, `crop`, `download`, `eye`, `frame`, `hand`, `image`, `layers`, `line`, `link`, `lock`, `maximize`, `minus`, `mouse-pointer`, `move`, `paint-bucket`, `pause`, `pen`, `play`, `plus`, `redo`, `rotate-ccw`, `rotate-cw`, `save`, `search`, `settings`, `shapes`, `sparkles`, `square`, `sticky-note`, `text`, `trash`, `undo`, `unlock`, `upload`, `wand`, `zoom-in`, and `zoom-out`.

HTML modules can register the same app chrome through `ui` from `@arg-ai/sdk` whenever Scripts are enabled. App chrome needs no Workspace access grant. See https://developers.arg.ai/guides/sdk/embedded-apps for the current contract.

```html
<script type="module">
  import { ui } from "@arg-ai/sdk";
  const handle = ui.register(
    {
      leftToolbar: {
        groups: [{ id: "draw", tools: [{ id: "pen", label: "Pen", icon: "pen" }] }],
      },
    },
    {
      onTool(event) {
        if (event.toolId === "pen") activatePen();
      },
    },
  );
  // Call handle.update(nextChrome) as state changes and handle.dispose() on teardown.
</script>
```

### File-type icons

`@arg/ui` also ships the file icons Arg itself draws, so a preview that lists workspace files looks like the product rather than approximating it. Import them from the `@arg/ui/file-type-icons` and `@arg/ui/file-types` subpaths, or from `@arg/ui` directly.

- `FileTypeIcon` - the framed document silhouette used in the file tree, list and grid. Takes `filename`, optional `size` (default 32) and `className`.
- `FileTypeLogo` - the frame-less brand mark for the same type, same props.
- `FolderGlyph` - the folder icon, tinted for the `.skills` / `.agents` / `.arg` capability folders. Takes `name`, `size` and optional `className`.
- `getFileIconType(filename)` and `FILE_ICON_TYPE_BY_EXTENSION` - the extension to icon-type mapping behind all three, if you need to group or filter by type yourself. `getFileLogoGroup(filename)` reports a logo's footprint as `"square"`, `"horizontal"` or `"vertical"`.

Pass the whole filename, not the extension - the mapping reads the extension itself, and an unknown one falls back to a generic file icon rather than failing.

```tsx
import { FileTypeIcon, FolderGlyph } from "@arg/ui";

export default function FileRow({ name, isFolder }: { name: string; isFolder: boolean }) {
  return (
    <div style={{ alignItems: "center", display: "flex", gap: 8 }}>
      {isFolder ? (
        <FolderGlyph name={name} size={20} />
      ) : (
        <FileTypeIcon filename={name} size={20} />
      )}
      <span>{name}</span>
    </div>
  );
}
```

The icons carry their own colours and retint with the preview theme, so they need no styling from you.

React previews expose Actions through `@arg-ai/sdk` (backed by `actions`) and scoped persistent workspace files through `fs` from `@arg-ai/sdk`, with independent grants. Enabling one never enables the other.

React previews start with folder-scoped, read-only Workspace access. Source scanning suggests the permissions needed by direct SDK calls; the user can change grants in the preview permissions menu. Import the needed namespaces from `@arg-ai/sdk` and handle `disabled`, `read_only`, and `permission_denied` errors. See https://developers.arg.ai/guides/sdk/embedded-apps.

For the signed-in user, call `auth.principal()` from `@arg-ai/sdk` once at startup. It answers wherever a workspace member runs the app with Workspace access on, including from its `.app` launcher, and rejects with `unsupported_capability` on public share links and template previews - render a signed-out state then. Never infer identity from `file_list_versions` or a throwaway write (see the arg-sdk skill).

An **arg-app** is an internal app your team builds and runs inside Arg: a single self-contained `.html` file that becomes its own backend by reading and writing real workspace files — and reading the signed-in user's identity — **at runtime** via the `@arg-ai/sdk`. Data persists as ordinary workspace files, so a page turns into a durable tool: dashboards, CRMs, admin panels, trackers, note apps, blogs. No server, no database, no build step — just an HTML file sitting on the workspace filesystem.

Arg renders `.html` in a live-preview editor. Cloud workspaces use a per-file `sitearg.com` origin; local desktop workspaces use a sandboxed inline preview. Plain HTML files are created with `write_file` using standard markup. Filesystem access starts on in folder-scoped Read mode; when source-detected requirements exceed it, the first-open popup presents the complete file mode, inferred scope, and Actions request for one-click approval. Actions remain a separate session-only **Actions access** grant on the isolated web preview.

## Publishing an app template

Publish a named app from its `.app` launcher, not directly from the linked HTML/TSX/JSX file. This portable template path accepts only `kind: "file"` launchers targeting HTML, HTM, TSX, or JSX; hosted-Site and server launchers retain live external state and are not snapshot templates. Arg bundles a portable version 2 launcher, the linked entry, parsed local static imports and assets, plus any runtime data files selected in the publish flow. Explicitly select every representative file read through `fs` from `@arg-ai/sdk` or `db` from `@arg-ai/sdk`; source comments and examples are never treated as permission to publish a workspace file.

While an `.html` app is open in the editor (on its isolated preview origin, without Actions access), an edit that leaves every `<script>`, inline `on*` handler, `javascript:` URL and `<iframe srcdoc>` as it was is applied to the running page in place: the page keeps its scroll positions, form input, focus and script state, and its scripts do not run again. An edit to any script reloads the page, and so does an edit to text or an attribute the page's own script has rewritten. So a script that reads markup once at startup sees an element added by a later markup edit only after a reload; query the DOM when you need it rather than caching it at startup when the page should follow live edits.

An HTML, HTM, TSX, or JSX entry inside a file, folder, or workspace template also runs in the catalog's isolated preview when preview is enabled. Its `fs` access is read-only and confined to the published snapshot; it cannot read the viewer's workspace. A `.app` launcher gives that runnable entry a durable app identity and should still be used for an app template.

The catalog runs the launcher in an isolated Sitearg iframe on web or the on-device `arg-preview:` renderer on desktop. Its `fs` from `@arg-ai/sdk` is always read-only and can see only bundled snapshot files. Keep runtime data paths relative to the app source when possible so the same calls work in the preview and after cloning. A clone receives the complete bundle and a launcher whose entry path points at the cloned source.

## CRUD

`.html`/`.htm` are plain text — use your active Arg access method (`arg-mcp` / `arg-cli` — see `arg-files`). A static page needs nothing more. The rest of this skill covers the runtime `@arg-ai/sdk` that turns a static page into an arg-app.

## Runtime theme

In the web and desktop editor, an HTML preview with Scripts enabled receives the active Arg theme as exactly one runtime `<body>` class: `light`, `dark`, or `focus`. Theme generated pages - including `/me` pages - with explicit styles for all three classes, treating `focus` as its own design rather than a light alias. Use these classes instead of `prefers-color-scheme`, which may disagree with the user's selected Arg theme.

## Workspace files and Actions in apps

Use named imports from `@arg-ai/sdk` in HTML modules and React apps. Arg resolves the package in previews; no package installation or token is needed inside the app. Workspace access and Actions remain separate viewer grants. Read https://developers.arg.ai/guides/sdk/embedded-apps for setup, https://developers.arg.ai/guides/sdk/files for file methods, and https://developers.arg.ai/guides/sdk/actions for Action methods.

```html
<script type="module">
  import { actions, fs } from "@arg-ai/sdk";
  const notes = await fs.readJSON("./notes.json");
  const catalog = await actions.list({ query: "summarize" });
</script>
```

When many people add to one file - an order log, survey responses, a guest list - use `fs.append(path, text)` (for example one JSON line per entry in a `.jsonl`), never `read` then `write`: append never loses a row written at the same moment by someone else. In an app opened from a share link, a file is writable only if the link grants write access to it.

An app may need a static state or sign-in message when the host denies access. Handle the SDK's `SdkError` codes from the developer reference. Keep an HTML app in one document and use in-page state for navigation.

## Layout: mobile web, iOS, and Android

Every arg-app is also a mobile app. The iOS and Android Arg apps open workspace files in **full-screen web views**, and on the web an app renders in a pane that can be half a window wide. Author for the narrow end from the start — a layout that only holds together at desktop width ships as a broken phone app.

How much of the screen the app owns depends on the file type, and only one of them has to think about the notch:

| surface        | how the mobile apps host it                                                                                                                                                                | what to handle               |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------- |
| `.html`/`.htm` | the **top-level document of an edge-to-edge web view** — it draws behind the status bar, notch, and home indicator, with the native back / chat / "…" controls floating on top of the page | breakpoints _and_ safe areas |
| `.tsx`/`.jsx`  | the editor host, which already reserves room for the native chrome above the preview and the composer below it                                                                             | breakpoints only             |
| `.server`      | a full-screen view with a real native top bar above the web view                                                                                                                           | breakpoints only             |

### Breakpoints

Every one of those surfaces runs the app in its own frame or web view, so `@media (max-width: …)` and `100vw` measure **the pane the app is in**, not the device. That is what you want: one set of queries gives you a phone layout on a phone and a narrow-pane layout when the app sits beside the code editor on desktop. Author mobile-first, then widen.

```css
/* base: one column, comfortable at ~320px */
.grid {
  display: grid;
  gap: 1rem;
  grid-template-columns: 1fr;
}
@media (min-width: 640px) {
  .grid {
    grid-template-columns: repeat(2, 1fr);
  } /* large phone, narrow pane */
}
@media (min-width: 1024px) {
  .grid {
    grid-template-columns: repeat(3, 1fr);
  } /* tablet, desktop */
}
```

- Assume the narrowest real width is **320 CSS px**. Don't put a fixed width or a `min-width` wider than that on a top-level container, and let tables, toolbars, and card rows wrap or scroll rather than overflow.
- Use `100dvh` rather than `100vh` for a full-height shell — mobile browser chrome makes `vh` overshoot.
- Touch targets want ~44px of height, and a control that only appears on `:hover` has no equivalent on touch — keep the action visible or reachable from a tap.
- Give text inputs `font-size: 16px` or larger. iOS zooms the page in when a smaller input takes focus.

### Safe areas (`.html` apps)

An `.html` app is the top-level document, and the host does not author its viewport metadata, so the viewport tag is yours to write. Write it **together with** the padding below, never on its own:

```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
```

`viewport-fit=cover` does two things at once. It makes `env(safe-area-inset-*)` report real values on iOS — without it they are all `0` and safe-area padding silently does nothing — and it opts the page into drawing under the system chrome, which iOS otherwise keeps a scrolling page clear of on its own. Adding the tag and then padding only a fixed header pushes the rest of the body under the clock, so take both halves or neither.

```css
:root {
  --safe-top: env(safe-area-inset-top, 0px);
  --safe-bottom: env(safe-area-inset-bottom, 0px);
  --safe-left: env(safe-area-inset-left, 0px);
  --safe-right: env(safe-area-inset-right, 0px);
}

/* Android's web view reports the status bar as 0 - it tracks display cutouts only -
   so the native case needs a floor of its own. The mobile apps load an .html app as
   the top-level document; inside Arg on the web it is framed, with app chrome around
   it and no system chrome behind it. */
html[data-arg-fullscreen] {
  --safe-top: max(env(safe-area-inset-top, 0px), 24px);
  --safe-bottom: max(env(safe-area-inset-bottom, 0px), 16px);
}

.app-bar {
  padding-top: var(--safe-top);
}
.bottom-bar {
  padding-bottom: var(--safe-bottom);
}
.page {
  padding-left: max(var(--safe-left), 1rem);
  padding-right: max(var(--safe-right), 1rem);
}
```

```html
<script>
  if (window.top === window.self) document.documentElement.dataset.argFullscreen = "";
</script>
```

This costs nothing anywhere else: the insets resolve to `0` in a framed preview on desktop and mobile web, and the floor only applies to the top-level native case, so every other layout renders exactly as it did.

**The native controls float over the page rather than beside it.** iOS puts back at the top-left, chat and "…" at the top-right, and a collapsed chat control at the bottom-left that expands into a full composer; Android puts back at the top-left, "…" at the top-right, and chat at the bottom-left. Keep your own controls out of those corners at narrow widths, or put them in a bar that the safe-area padding above has already pushed clear.

A `.tsx`/`.jsx` app needs none of this, and cannot do it anyway: Arg builds that document, so the viewport tag is not yours, and a nested preview frame never inherits the device insets — `env(safe-area-inset-*)` is `0` there on every platform. The host reserves the room instead. Reach for `.html` when an app genuinely has to sit against a phone's edges.

None of this applies to a HyperFrames composition — those are fixed-resolution motion graphics and scale through the `html { font-size: min(…vw, …vh) }` rule described below, not through breakpoints.

## Motion graphics: HyperFrames compositions (`.html`)

An `.html` file can also be a **[HyperFrames](https://hyperframes.heygen.com) composition** — HeyGen's "write HTML, render video" format. Arg detects one from its markup, gives its preview a video transport, offers a **Timeline** mode that edits its clips' timing like a video editor, and lets a `.video` project carry it as a timeline clip that seeks with the playhead and rasterises into the exported MP4.

Reach for it when the user asks for a **motion graphic**: an animated title card, a kinetic-typography intro, a lower third, an animated explainer, a launch or release video. Use a plain `.html` page for anything interactive, and `.design` for a static layout.

A composition is an ordinary HTML document plus two things:

1. **A declaration on `<html>`** — `data-composition-id`, `data-composition-duration` (seconds), and `data-resolution` (e.g. `1920x1080`).
2. **A seekable animation.** A **paused** GSAP timeline is the norm; Lottie and CSS/Web Animations also work.

```html
<!DOCTYPE html>
<html data-composition-id="intro" data-composition-duration="6" data-resolution="1920x1080">
  <head>
    <style>
      html,
      body {
        margin: 0;
        background: #07080b;
      }
      #title {
        position: absolute;
        top: 40%;
        left: 120px;
        font: 800 140px system-ui;
        color: #fff;
      }
    </style>
  </head>
  <body>
    <div id="title">Ship it</div>
    <script>
      const tl = gsap.timeline({ paused: true });
      tl.fromTo("#title", { opacity: 0, y: 60 }, { opacity: 1, y: 0, duration: 1 }, 0.2);
    </script>
  </body>
</html>
```

That example loads no GSAP: **you do not need a `<script src>` for it.** When a document declares the composition attributes but no animation library, Arg supplies a pinned GSAP build. Add your own tag only to pin a different version or to use Lottie.

### Scenes as timed clips

Put each scene, image or media element on the timeline with HyperFrames' clip attributes rather than showing and hiding it from GSAP. Arg shows a timed element only inside its window, and the **Timeline** mode reads and writes exactly these attributes - so a user can move, trim, retrack or delete a scene there and the change lands in this file:

```html
<section id="intro" class="clip" data-start="0" data-duration="3" data-track-index="0">…</section>
<section id="result" class="clip" data-start="intro - 0.5" data-duration="4" data-track-index="1">
  …
</section>
<img
  id="logo"
  class="clip"
  src="./brand/logo.png"
  data-start="1"
  data-duration="2"
  data-track-index="2"
/>
```

- `data-start` is seconds, or another clip's id meaning "when that clip ends" (`intro`, `intro + 0.5`, `intro - 0.5`). Give every timed element a unique `id`.
- `data-duration` is its slot in seconds. An image without one lasts 3s; media without one run to the end of their source.
- `data-track-index` is only the Timeline row it is drawn on - it does not set paint order (use `z-index`) and two clips on one track may overlap.
- The current schema declares the composition on a root element instead of `<html>` - `<div id="root" data-composition-id="main" data-width="1920" data-height="1080" data-duration="6">` - and Arg recognises both forms.

Rules that decide whether it renders at all:

- **The timeline must be `paused: true` and driven only by seeking.** Never animate from `setInterval`, `requestAnimationFrame` state, or a wall clock — none of those can be parked on a frame, so the composition exports as a frozen or wrong frame even though it looks right playing.
- **Prefer `fromTo` with explicit endpoints.** GSAP applies a `fromTo`'s from-state when the tween is built, so a scene's _exit_ tween can overwrite its _entry_ — give exits `immediateRender: false`. Otherwise every later scene is visible from frame 0.
- **Keep assets inline or in the workspace.** Export rasterises the frame through an SVG snapshot; a cross-origin image taints it and the clip drops that frame. Inline SVG, data URIs and CSS gradients are safe.
- **Use system font stacks** unless a webfont is embedded as a data URI — an external font does not load inside the export snapshot, so the exported type falls back and reflows.
- **Make it resolution-independent** if it will also be previewed at pane size: set `html { font-size: min(<100/W>vw, <100/H>vh) }` and lay out in `rem` so 1rem is one design pixel, then animate with `scale` / `opacity` / `xPercent` / `yPercent` / `clip-path` rather than raw pixel offsets.
- **The last tween sets the length.** If the authored `data-composition-duration` is longer than the final tween's end, pin it (`tl.set({}, {}, 14)`) or the composition is cut short.

### Audio in a composition

A composition carries its own mix. Put an `<audio>` (or a `<video>` with sound) in the markup and give it timing attributes; Arg plays it in the preview and **mixes it into the exported video**.

```html
<audio src="/audio/vo.mp3" data-start="2" data-duration="6" data-volume="0.9"></audio>
<audio
  src="/audio/bed.mp3"
  data-start="0"
  data-duration="14"
  data-volume="0.5"
  data-automation='{"version":1,"lanes":[{"target":"volume","points":[{"t":0,"v":1},{"t":2,"v":0.35}]}]}'
></audio>
```

| attribute                                     | meaning                                                                                        |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `data-start`                                  | composition seconds it starts at - **required**, and what marks an element as scheduled at all |
| `data-duration`                               | composition seconds it occupies; omit to run to the end of the source                          |
| `data-media-start` (or `data-playback-start`) | seconds into the source to start from                                                          |
| `data-playback-rate`                          | 0.1-5                                                                                          |
| `data-volume`                                 | level, 0-1                                                                                     |
| `data-automation`                             | volume envelope: `t` is seconds from the element's own start, `v` is 0-1                       |

An `<audio>` with **no** `data-start` is left entirely alone - it is yours to drive.

Automation lanes hold their first value backwards and their last forwards, so a bed that begins before a voiceover needs an explicit `{"t":0,"v":1}` point or it starts out already ducked. `data-volume` and a lane multiply: a bed at `0.5` ducking to `0.35` reaches `0.175`.

Reference workspace audio by path (`/audio/vo.mp3`) - Arg signs those before mounting the composition.

**Not supported:** `data-fx-chain` and `data-fx-carve` (EQ, compressor, limiter, gate, delay, reverb, chorus, phaser, bitcrush, and voiceover carve). A composition that declares them still plays and still exports, but **dry** - Arg says so rather than shipping a mix that sounds plausible and is wrong. Bake the effect into the source file, or mix on the `.video` timeline instead.

To use one in a video: open a `.video` and drag the `.html` file onto the timeline, or use **Insert → Composition**. See `arg-file-video-edit` for the `hyperframes` clip's fields.

## Finish an app with a `.app` launcher

**A `.html`, `.tsx` or `.jsx` file you built as an app is not finished until a `.app` launcher points at it.** Write one every time, in the same turn, unless the user asked for a component, a prototype, a page fragment or something else that is plainly not an app. Do not ask first - it is a small JSON file beside the source, and it is what the user meant by "build me an app".

The reason is that the source file alone is invisible as an app:

- **The Apps surface lists `.app` launchers and nothing else**, on web, desktop, iPhone and Android. A bare `.html` file never appears there, so the user's only route back to it is remembering which folder it is in.
- **Only a launcher can be pinned** - to a person's rail, or by an organization admin to everyone's Apps.
- **The launcher owns the name and the icon.** `q3-dash-v2.html` becomes **Q3 revenue** with your artwork, and that icon becomes the file's glyph everywhere it appears.
- **The launcher's `entry` carries the file's registry id as well as its path**, so renaming or moving the source does not break the app.
- **One consent sheet instead of many.** Everything the app needs - workspace files beyond its own folder, Actions, devices - is declared once (see below) and asked once.

Write it to the workspace root as `<Name>.app`, and keep the name collision-free:

```json
{
  "version": 2,
  "name": "Q3 revenue",
  "icon": "<svg xmlns=\"http://www.w3.org/2000/svg\" viewBox=\"0 0 24 24\">...</svg>",
  "entry": { "kind": "file", "id": null, "path": "/dashboards/q3-revenue.html" },
  "permissions": { "files": { "access": "readwrite", "scope": "folder" } }
}
```

Five rules for the file itself:

- `entry.path` is workspace-rooted and leading-slashed. `entry.id` may be `null`; Arg fills in the registry id the first time the launcher is opened, and the pointer becomes rename-safe from then on.
- `icon` is **inline SVG markup**, not a URL, a data URI or an emoji, and at most 64 KB. It renders through an inert image boundary, so scripts and external references in it never run - draw a simple, legible mark rather than importing one. A launcher with no icon gets a generic placeholder, which is worth avoiding.
- `permissions` is optional and should reflect what the source actually uses - the narrowest `files` scope that works, only the Action ids it calls, only the devices it touches. Omit the key entirely for an app that reads nothing beyond its own folder.
- `file_types` is optional and registers the app as an editor/viewer of those formats (see below). Omit it for an app that is not about one file type.
- One launcher per app. Do not write a second `.app` pointing at a file that already has one.

A `.app` can also point at an existing, deprecated `.server` file (`entry.kind` stays `"file"`) or at a published Site (`entry.kind` is `"site"` with a `siteId`), so a running app and a deployed one get the same tile.

## The picture a shared link shows

When someone pastes a link to an app (its `.html`, `.tsx`, `.jsx` or `.app`) into Slack, the card carries a screenshot. A link share is not anyone choosing to run the app, so its scripts run for that screenshot only when the source opts in:

- `.html`: `<meta name="arg-live-preview" />` in the `<head>`.
- `.tsx` / `.jsx`: the same `<meta>` element in the returned tree, or a leading `/* @arg-live-preview */` comment.

Without the marker an `.html` page is photographed with scripts off - its markup and CSS only - and a `.tsx` / `.jsx` app gets no picture, since it is blank without scripts. A `.app` launcher is pictured as the file it launches, so the marker goes in that file. Add it to an app that is finished and draws something worth showing on load; leave it off a page whose first paint is a login, a spinner or a "loading data" state.

## Registering an app as a file type's editor

An app built around one format - a CSV grid, a kanban board, a log reader - can say so, and every file of that format then offers it in its **App switcher** beside its own editor, under **Workspace apps**:

```json
{
  "version": 2,
  "name": "Grid",
  "icon": "<svg viewBox=\"0 0 24 24\">...</svg>",
  "entry": { "kind": "file", "id": null, "path": "/apps/grid.tsx" },
  "file_types": ["csv", "tsv"],
  "permissions": { "files": { "access": "readwrite", "scope": "folder" } }
}
```

- `file_types` is a list of **extensions without the dot**, lowercase, at most 32. `".CSV"` and `"csv"` are the same type; anything that is not a plain extension is dropped when the manifest is read.
- Only a `kind: "file"` launcher pointing at `.html`, `.htm`, `.tsx` or `.jsx` can register. A hosted Site and a `.server` cannot stand in for a file's editor, so a declaration on either is kept in the file and never offered.
- **When the app opens this way, `@arg-ai/sdk` is anchored on the file it was opened on, not on the app's own source.** `arg.context.path` is that file, `arg.context.dir` is its folder, `fs.read("./sibling.json")` resolves beside it, and folder-scoped access covers it. Do not hard-code a path, and do not assume `arg.context.dir` is the folder your app lives in.
- **Reach the file through `document`, not `fs`.** `document.current()` describes it, `read()` returns its bytes WITH the revision they are at, and `write(content, { expectRevision })` refuses to overwrite a change you never saw (`code: "conflict"`) - which plain `fs.write` cannot do. `document.collaborate()` joins the file's live Yjs room, so an edit is the same edit the file's own Arg editor sees and persists. The whole namespace is in the arg-sdk skill; from `@arg-ai/sdk` it is the `document` named export.
- The app is opened the same way from Apps, where there is no such file - `arg.context.path` is then the app's own source. Branch on the extension of `arg.context.path` if the two cases need different screens.
- Declare `files.access: "readwrite"` only if the app actually writes the file back. A viewer wants `read`.
- The registration is workspace-wide: one launcher serves every file of the types it names, and nothing is written to those files.
- Any extension works, including one Arg has no editor of its own for. A `.log` file with a registered reader gets an App switcher it would otherwise not have.
- **Multiplayer.** Every app started from its `.app` launcher already shares a presence-only room with everyone else running it (`document.collaborate()` on the launcher). For shared state that lasts, register a type of its own (`"file_types": ["farm"]`) and have people open the same `team.farm` - that room carries Yjs state as well. The arg-sdk skill's "Multiplayer" section has the presence and persistence rules.

## Declaring permissions in a `.app` launcher

A `.app` launcher can declare, in one optional top-level `permissions` object, everything its app needs beyond reading its own folder. Opening the app then asks the user **once** for all of it, on one sheet, and Arg remembers that person's answer on that device - web, desktop, iOS and Android each keep their own. It asks again only when the part of the declaration the target can use changes or the launcher is pointed at a different file or Site. Declare what the app actually uses, and nothing more:

```json
{
  "version": 2,
  "name": "Standup",
  "icon": "<svg viewBox=\"0 0 24 24\">...</svg>",
  "entry": { "kind": "file", "id": "argfile_<uuid>", "path": "/apps/standup.tsx" },
  "permissions": {
    "files": { "access": "readwrite", "scope": "folder" },
    "actions": ["file_read", "text_generate"],
    "devices": ["camera", "microphone"]
  }
}
```

- `files` - `access` is `"read"` or `"readwrite"`, `scope` is `"folder"` (the target file's own folder) or `"workspace"`. A missing or unknown value falls back to `read` / `folder`.
- `actions` - the Actions the app may run through `@arg-ai/sdk`, at most 32 entries. An entry is an exact Action id (lowercase letters, digits and underscores), a prefix wildcard ending in `*` such as `"slack_*"`, or `"*"` for every Action. Once allowed they run without the per-preview confirmation, and **anything else is refused** with code `action_not_declared` and the message `This app did not declare the Action "<id>" in its .app permissions.`, so cover every Action the app calls, including ones whose id it builds at run time - a wildcard is the way to declare those. An allowed app that declares no `actions` gets no Actions at all. Keep the declaration as narrow as the app allows: `"*"` is shown to the user as **Run any Action** and is a much bigger thing to agree to than a named list. Entries another entry already covers are dropped when the manifest is read, so `["*", "file_read"]` is stored and asked about as `["*"]`.
- `devices` - permissions-policy feature names: `accelerometer`, `autoplay`, `camera`, `clipboard-read`, `compute-pressure`, `display-capture`, `gamepad`, `geolocation`, `gyroscope`, `hid`, `idle-detection`, `local-fonts`, `magnetometer`, `microphone`, `midi`, `payment`, `publickey-credentials-create`, `publickey-credentials-get`, `serial`, `storage-access`, `usb`, `window-management`, `xr-spatial-tracking`. The app's frame is delegated exactly these; the browser or the phone may still ask the first time.

Unknown ids and names are dropped. A hosted Site or `.server` target uses only `devices` - a `.server` declares its own Actions in the `.server` file. Once allowed, the declaration is everything the app gets: undeclared `files` means reading its own folder only, and any per-file setting the user chose for that file does not add to it. The desktop app refuses `display-capture`, `hid`, `serial` and `usb` to embedded apps whatever the answer, so the sheet does not offer them there.

A declaration that asks for nothing beyond reading the app's own folder - `"permissions": {}`, `files` of `read` / `folder` alone, or a Site launcher that declares only `files` or `actions` (which no Site can use) - shows no sheet and grants nothing: the app behaves exactly as if it had no `permissions` object, with per-file prompts and toggles.

If the user answers **Don't allow**, the app gets **no Actions at all** - not even ones the user once allowed for the file - and otherwise runs with ordinary preview access, so keep degrading gracefully (check `arg.canWrite`, catch a refused Action or device). **Save as .app** on web, desktop, iOS and Android fills `permissions` from source-detected file mode and scope, literal Action ids and device APIs; folder-scoped read needs no declaration. It follows the app's workspace imports (`import`/`export … from`, `import()`, `require()`, and an HTML `<script src>`) so an Action called from a module rather than the entry file is declared too, up to 64 files. A dependency it cannot resolve - a dynamic `import(expr)`, a module fetched over https, an id assembled at run time - is still invisible, so check the launcher's Permissions after saving. On web and desktop, the open launcher's Settings cog shows **Restore permissions** after a denial; every client can also reopen the same consent sheet from its app permissions menu.

## Apps several people use: who can edit what

When an app has roles - admins and editors change things, everyone else looks - **put the roles in Arg access, not in app logic.** Arg checks every read and write against the person's access, from the app and from anyone opening the file directly, so the app has nothing to enforce. Do not build a "permission gate" where the app writes a request file and an automation checks a roles list and applies the change: every edit waits 30-60 s or more, a file-change automation runs one at a time and folds whatever queued meanwhile into one follow-up run, the app has to poll for the result, and the data is still writable by anyone with workspace write access.

- **Roles are grants.** Everyone gets read access to the workspace. Each editor gets `write` on the folder they own (`/brands/acme/`); admins get `manage` on the parent (`/brands/`). Folder grants flow to everything inside and only ever add to the workspace role - there is no deny - so anyone who should only view must have read-only workspace access.
- **Grant from a manager's script, not from the app.** Embedded apps get `unsupported_capability` for `permissions.*`. Someone with `manage` on the folder grants from the Share dialog, or from an agent script or server client with `arg.permissions.shareFolder(path, { userId, permission })` (`read`, `write` or `manage`; user principals only - a service account is refused). List and revoke with `GET /api/workspaces/:workspaceId/permissions?path=...` and `DELETE /api/workspaces/:workspaceId/permissions/:permId`, both needing `manage` on the path. If the app keeps its own roles list (`roles.json`), it is a display mirror that script syncs to the grants; it never decides anything.
- **Write directly and show the refusal.** The app calls `fs.write` / `fs.writeJSON` itself. When Arg refuses, the call rejects with an `SdkError` whose `code` is `access_denied` or `permission_denied` (or `read_only` when the whole preview is read-only): say "You can view this brand but not edit it" and disable that item's edit controls from then on. Do not pre-check against the app's own roles list.
- **Shape data so writers don't collide.** One file per item (`/brands/acme/products/<sku>.json`) rather than one big file, so two editors never overwrite each other and a folder grant covers exactly what its owner edits. `fs.write` is last-write-wins by design; use `fs.append` for logs and activity feeds, and `document.write(content, { expectRevision })` for the file the app was opened on.
- **Who did what comes from Arg.** Every save is a file version with its author (Version history; `actor_email` from the automation `list-file-versions` step), and a file-change run carries `trigger.output.actor`. Do not hand-roll an audit log written through a gate.
- **Long or agent work runs per item.** Declare `automation_run` in the `.app` and start one run per item from the app: each call starts a fresh run as the person who clicked, so it can touch only what they can. Have each run write its own status file (`/jobs/<id>.json`) for the app to show; never funnel work through one queue file. Keep file-change automations for after-the-fact bookkeeping (notify, index, summarise), not for an action someone is waiting on.
- **Keep a gate only for what people cannot do themselves.** A request file picked up by a deployed automation (running as its service account) suits a rare privileged step - create a brand, run an export - and protects something only if the people filing requests cannot write the data it guards.
- **Watching costs a round trip per file per tick.** `fs.watch` polls each path every 2.5 s by default. Watch one manifest or stamp file that writers bump rather than every item, stop watchers you no longer need, and treat a missing file as empty instead of re-reading it in a loop.
- **Identity is `auth.principal()`.** Use it to label and default views. Never work out who the viewer is by writing a file and reading back its version author.

```json
"permissions": {
  "files": { "access": "readwrite", "scope": "workspace" },
  "actions": ["automation_run"]
}
```

```ts
import { actions, fs } from "@arg-ai/sdk";

async function saveProduct(brand: string, sku: string, product: Product) {
  try {
    await fs.writeJSON(`/brands/${brand}/products/${sku}.json`, product);
  } catch (error) {
    if (["access_denied", "permission_denied", "read_only"].includes(error?.code)) {
      return markReadOnly(brand); // show the refusal, disable this brand's editing
    }
    throw error;
  }
}

// One run per item, as the clicker; the automation writes /jobs/<id>.json as it goes.
await actions.run("automation_run", {
  file_path: "/automations/write-copy.automation",
  trigger_input: { brand, sku },
});
```

## Guidance

- **Every app you build gets a `.app` launcher in the same turn** - see "Finish an app with a `.app` launcher". A `.html`/`.tsx`/`.jsx` file on its own never reaches the Apps surface, cannot be pinned, and carries the filename as its name. Skip it only for a component, a prototype or a page fragment that is plainly not an app.
- **Prefer storing data in plain `.json` files** so it stays inspectable and editable inside Arg.
- Supported on web, desktop, iOS, and Android - always feature-detect for pages opened outside Arg.
- HTML and React apps, Sites and `.server` apps may use browser device APIs - `navigator.mediaDevices.getUserMedia` (camera, microphone), geolocation, clipboard read, WebMIDI and the like - but only once the user allows it for that file. An HTML or React app whose source calls one gets a one-time per-file "Use your camera, microphone and other devices" prompt in Arg before the browser's own prompt; a Site or `.server` needs **Allow camera, microphone and other devices** turned on from its More menu on web. The grant belongs to what a `.app` launcher points at, so repointing the launcher needs it allowed again. A `.app` that declares its `devices` (see "Declaring permissions in a `.app` launcher") asks for them on its own consent sheet instead. Until then (and always in public or shared previews) the call is refused, so always catch the rejection and show a usable fallback when access is off, the user says no, or the device is unavailable. Fullscreen, clipboard write, picture-in-picture and Web Share need no grant. Screen capture (`getDisplayMedia`) works in the browser but is refused in the desktop app.
- **`.server` is deprecated and being retired.** Build new apps as file-backed arg-apps on `@arg-ai/sdk`, or publish a Site (`arg-sites`) for anything built or server-rendered. Never write a new `.server`. If the app needs what neither can do yet - a long-running process, WebSockets, or a non-JS backend - tell the user Arg does not support that for new apps. Move an existing one with the guide at https://arg.ai/docs/guides/migrate-servers. The chat's server tools are off unless the user turns them on in the composer. The rest of this section describes existing servers.
- A **`.server`** file is a JSON config (`command`, `port`, optional `exec`/`timeout`, and optional `access`) that launches a process in a sandboxed container. `access` can be `"public"`, `"personal"`, or `"workspace"` and defaults to `"public"` for compatibility. Personal servers require a human launcher and only that launcher can open them; workspace servers require workspace-wide read access. A `.server` can be the `kind: "file"` target of a version 2 `.app` launcher, so it gets a named/icon-bearing tile on every platform while retaining the ordinary server launch, review, access, and stop lifecycle. The server editor's More menu can create that root launcher with **Save as .app**. The `deploy_server` chat tool is not offered over MCP; edit an existing `.server` file and let the user launch it.
- A `.server` that needs built-in workspace Actions declares the smallest explicit allowlist, for example `"actions": ["file_read", "text_generate"]`. Only declared Actions whose backend is not `integration` are visible or runnable. The file will not auto-launch; the user must review and launch it. Server code can use the preinstalled `arg-action` helper through injected `ARG_API_URL`, `ARG_WORKSPACE_ID`, and `ARG_ACTION_TOKEN`. Treat the token as sensitive: never print, persist, return, or copy it into source. It is revoked with the tunnel or when the launching principal loses authority. Servers run from the live workspace mount, so requests from the approved audience and collaborators who change live server code can exercise the declared Actions until the server stops.
- A `.server` that calls a third-party API declares portable provider aliases, for example `"integrations": { "github": { "provider": "github" } }`. Never write OAuth tokens, PATs, refresh tokens, connection ids, or an upstream base URL into the file or generated source. Arg asks the user to bind each alias to one of their real connections when they explicitly launch the server; an integration-enabled file does not auto-launch. The connection keeps its existing owner: user-owned connections run only as that user, and service-account-owned connections run only as that service account. Runtime ownership checks support service accounts, but the current connection creation flow provisions user-owned connections only.
- Server code calls the integration broker at `${ARG_INTEGRATIONS_URL}/${alias}/${relativePath}` with `Authorization: Bearer ${ARG_INTEGRATIONS_TOKEN}`. The broker URL already includes `/api/server-integrations/v1`; append only the alias and provider-relative path, never an absolute provider URL. The broker attaches the real provider credential without exposing it to the sandbox. Treat the broker token as sensitive, never print or persist it, and never return it to a tunnel client. Servers run from the live workspace mount: collaborators who change server code can change what the approved audience executes until the tunnel is stopped or relaunched. Use the narrowest provider scopes available for unattended servers.
- **Publish a folder as a durable hosted website (Sites).** When the goal is a real, versioned website on its own subdomain — not an app that only runs inside Arg's preview — deploy a workspace folder as a **Site** on `<slug>.sitearg.com`. Sites build and serve static folders and framework apps (`static`, `vite`, `astro`, `next` — auto-detected from `package.json`), keep a version history you can promote/roll back, and can be `workspace`-only (default) or `public`. Deploy from the **Deployments** hub in the app, or over MCP with `deploy_site` (pass `source_path`; optionally `slug`, `framework`, `access`, `display_name`) — it returns the live `url`. Sister tools: `list_sites`, `get_site_deploy` (poll a framework build until live), `promote_site_version` (rollback), `set_site_access`, `get_site_share_link`, `delete_site`. Choose Sites over an arg-app when you want a shareable, deployed site with clean URLs and versioning; choose an arg-app when the page must read/write live workspace files at runtime via `@arg-ai/sdk`.
- **Share an inline artifact without a workspace.** Construct a `/view?type=<type>&content=<content>` URL to render a read-only artifact directly in the viewer with no workspace required. Supported types: `design`, `video`, `daw`, `psd` (base64 payload), `whiteboard`, `kanban`, `csv`, `html`, `tsx`, `jsx`. The `content` parameter is the raw file text (UTF-8 for all types except `psd`). JSON-based types (`design`, `video`, `daw`, `whiteboard`, `kanban`) must receive a JSON object. HTML and React documents execute only on their own isolated `sitearg.com` origin — the same cross-origin sandbox as workspace previews. The preview is read-only: `@arg-ai/sdk` is unavailable and there is no workspace file system access. A viewer can use **Save to Arg** to authenticate, choose a destination, and save a copy into a workspace.
