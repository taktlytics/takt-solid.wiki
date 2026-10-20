<div align="center">

# @vskstudio/takt-solid

**Idiomatic SolidJS wrapper for [Takt](https://github.com/taktlytics/takt-core) privacy-friendly analytics.**

[![npm version](https://img.shields.io/npm/v/@vskstudio/takt-solid?color=2c4f7c&logo=npm)](https://www.npmjs.com/package/@vskstudio/takt-solid)
[![solid 1.8+](https://img.shields.io/badge/solid-1.8%2B-2c4f7c?logo=solid&logoColor=fff)](https://www.solidjs.com)
[![license](https://img.shields.io/npm/l/@vskstudio/takt-solid?color=2c4f7c)](./LICENSE)

</div>

---

A thin, SSR-safe Solid layer over [`@vskstudio/takt-core`](https://www.npmjs.com/package/@vskstudio/takt-core). It never changes the wire payload or the privacy guarantees — it just makes Takt feel native in a Solid app.

- **`<Takt>` component** — drop it once near the root; it boots analytics in `onMount` and provides the instance to the tree.
- **`useTakt()`** — grab the live instance anywhere; returns a never-throwing no-op before mount or during SSR.
- **`createTaktEvent()` & `<TaktEvent>`** — declarative click tracking.
- **`<takt-analytics>` custom element** — framework-agnostic, Solid-free embed for non-Solid pages.

## Install

```bash
pnpm add @vskstudio/takt-solid @vskstudio/takt-core
```

`solid-js` (`^1.8`) and `@vskstudio/takt-core` are peer dependencies. Since 0.8.0 (route redaction), the core peer is `>=0.10.0`. Since 0.10.0, the core peer is `>=0.12.1`.

## Quick start — provider + accessor

Mount `<Takt>` once near your root. It fires an initial pageview, wires SPA navigation, and provides the instance to every descendant:

```tsx
import { Takt } from '@vskstudio/takt-solid'

export function App() {
  return (
    <Takt domain="example.com" outbound files={['pdf', 'zip']}>
      <Routes />
    </Takt>
  )
}
```

Then track custom events from any descendant:

```tsx
import { useTakt } from '@vskstudio/takt-solid'

export function SignupButton() {
  const takt = useTakt()
  return (
    <button
      onClick={() =>
        takt.track('Signup', {
          props: { plan: 'pro' },
          revenue: { amount: '29.00', currency: 'EUR' },
        })
      }
    >
      Sign up
    </button>
  )
}
```

`useTakt()` always returns a usable instance: before `<Takt>` mounts (or during SSR) it hands back a never-throwing no-op, so your handlers never crash.

## `<Takt>` props

| Prop               | Type                  | Default              | Description                                                     |
| ------------------ | --------------------- | -------------------- | -------------------------------------------------------------- |
| `domain`           | `string`              | `location.hostname`  | Site identifier sent with every event.                         |
| `endpoint`         | `string`              | `/api/event`         | Ingestion endpoint.                                            |
| `outbound`         | `boolean`             | `false`              | Auto-track outbound link clicks.                               |
| `files`            | `boolean \| string[]` | `false`              | Auto-track file downloads; pass extensions to restrict.        |
| `spa`              | `boolean`             | `true`               | Track SPA navigations (pushState/replaceState + popstate).     |
| `respectDnt`       | `boolean`             | `true`               | Suppress events when the browser's Do Not Track is enabled.    |
| `excludeLocalhost` | `boolean`             | `true`               | Suppress events on localhost and private IP ranges.            |
| `exclude`          | `string[]`            | —                    | Path prefixes never tracked, e.g. `['/app', '/account']` (segment-bounded, checked at send time). |
| `scrubUrl`         | `(url: string) => string` | —                | Transform URLs before they are sent: page, referrer, and the `url` prop of outbound-link and file-download events. Component prop only. |
| `debug`            | `boolean`             | `false`              | Log each payload to the console before sending.                |
| `redactRoutes`     | `string[]`            | none                 | Route patterns sent as the pattern instead of the real path, e.g. `['/verify/:token']`. See [Route redaction](#route-redaction). |
| `routeTemplates`   | `boolean`             | `false`              | Send every page as its route template (`/blog/:slug`). Needs `routeTemplate`. |
| `routeTemplate`    | `() => string \| null \| undefined` | none | Returns the current route template. Use `solidRouterTemplate(useCurrentMatches())` with `@solidjs/router`. |
| `redactUndecodablePaths` | `boolean` | `true` | Send an undecodable path as `/[redacted]`. `false` decodes it leniently. Since 0.10.0. |
| `track404` | `boolean` | `false` | Report 404 pages. |

> Config props are read once when `<Takt>` mounts. Changing them afterwards has no effect, so remount the component to reconfigure. `routeTemplate` is the exception: it is read on every pageview.

## Route redaction

Since 0.8.0 (with `@vskstudio/takt-core` 0.10.0). Query strings are stripped by default, but path segments are sent as they are: `/verify/abc123` leaks the token. `redactRoutes` lists the sensitive routes; a matching path is sent as the pattern and every other path keeps its real value.

```tsx
<Takt domain="example.com" redactRoutes={['/verify/:token', '/reset/:code', '/invoices/:id']}>
  <App />
</Takt>
```

Patterns accept Solid Router syntax (`:param`, `:param?`, `*rest`) as well as `[param]`, `[[optional]]`, `[...rest]`, `(group)`, `*` and `**`. The rule covers the page URL, same-origin referrers, outbound and download link destinations, and 404 paths.

For a fully private app, `routeTemplates` sends every page as its route template: `/blog/hello` becomes `/blog/:slug`. With `@solidjs/router`, call `useCurrentMatches()` in a component rendered under the router and hand it to `solidRouterTemplate()`, which returns the `pattern` of the deepest matched route:

```tsx
import { Router, Route, useCurrentMatches, type RouteSectionProps } from '@solidjs/router'
import { Takt, solidRouterTemplate } from '@vskstudio/takt-solid'

function Layout(props: RouteSectionProps) {
  const matches = useCurrentMatches()
  return (
    <Takt domain="example.com" routeTemplates routeTemplate={solidRouterTemplate(matches)}>
      {props.children}
    </Takt>
  )
}

export function App() {
  return (
    <Router root={Layout}>
      <Route path="/" component={Home} />
      <Route path="/blog/:slug" component={Post} />
    </Router>
  )
}
```

`solidRouterTemplate` only needs an accessor returning `{ route: { pattern } }[]`, so the package does not depend on `@solidjs/router`. When no route matches, `redactRoutes` still applies and the real path is sent otherwise. On a public site this mode merges every article into one row, so prefer `redactRoutes` there. The CDN snippet does not support these options. Details and pattern syntax: [core wiki, Privacy](https://github.com/taktlytics/takt-core/wiki/Privacy#route-redaction).

Since 0.10.0 (with `@vskstudio/takt-core` 0.12.1), a path that cannot be decoded, such as one with a malformed percent escape, is sent as `/[redacted]` by default, since the raw value may hide a secret. Pass `redactUndecodablePaths={false}` to decode it leniently instead.

## Declarative click tracking

Two equivalent ways to track a click without writing a handler.

**`createTaktEvent()`** returns an `{ onClick }` you spread onto any element:

```tsx
import { createTaktEvent } from '@vskstudio/takt-solid'

export function BuyButton() {
  const onBuy = createTaktEvent({ name: 'Buy', revenue: { amount: '9.00', currency: 'EUR' } })
  return <button {...onBuy}>Buy</button>
}
```

**`<TaktEvent>`** wraps a single child and composes its existing `onClick`:

```tsx
import { TaktEvent } from '@vskstudio/takt-solid'

export function SignupCta(props: { onClick: () => void }) {
  return (
    <TaktEvent name="Signup" props={{ plan: 'pro' }}>
      <button onClick={props.onClick}>Sign up</button>
    </TaktEvent>
  )
}
```

Both resolve the active instance at click time, so they work inside `<Takt>` or with an `init()`-driven core setup, falling back to core's default instance otherwise.

## Custom element (Solid-free)

For non-Solid pages, import the side-effecting `./element` entry to register `<takt-analytics>`. It bundles core and pulls in **no Solid runtime**:

```ts
import '@vskstudio/takt-solid/element'
```

```html
<takt-analytics domain="example.com" outbound files></takt-analytics>
```

Privacy attributes (`respect-dnt`, `exclude-localhost`, `spa`) are on by default and only disabled by an explicit `"false"`/`"0"`. Presence flags (`outbound`, `files`) activate when the attribute is present.

`redact-routes` takes comma-separated route patterns sent as the pattern, e.g. `redact-routes="/verify/:token, /reset/:code"`. `scrubUrl` is a function prop and has no attribute equivalent. `routeTemplates` has none either, since the element has no router. `track-404` enables 404 reporting, `file-extensions` (comma-separated) restricts `files` downloads, and `redact-undecodable-paths="false"` decodes undecodable paths leniently.

## SSR

`<Takt>` boots inside `onMount` and is guarded by Solid's `isServer`, so nothing touches `window`/`document` on the server. `useTakt()` returns the no-op during the server pass. Importing `@vskstudio/takt-solid/element` on the server is a no-op — registration is guarded behind a `customElements` check.

## Privacy

All privacy behavior lives in [`@vskstudio/takt-core`](https://www.npmjs.com/package/@vskstudio/takt-core): Do Not Track support, localhost exclusion, opt-in/opt-out consent, and a frozen wire payload. This wrapper never alters any of it.

### Consent before mount

`useTakt().optOut()`, `useTakt().optIn()` and `useTakt().isOptedOut()` work before `<Takt>` has mounted: they go straight to the stored choice, and so do the `optOut`, `optIn` and `isOptedOut` functions exported by the package. A consent banner can render first, and the instance created later honours the choice.

```tsx
import { createSignal } from 'solid-js'
import { isOptedOut, optIn, optOut } from '@vskstudio/takt-solid'

function AnalyticsToggle() {
  const [blocked, setBlocked] = createSignal(isOptedOut())
  const toggle = () => {
    blocked() ? optIn() : optOut()
    setBlocked(isOptedOut())
  }
  return <button onClick={toggle}>{blocked() ? 'Enable analytics' : 'Disable analytics'}</button>
}
```

## Widgets

Thin wrappers over the server-rendered badge SVG and embed page. `<TaktBadge>` renders an `<img>`, `<TaktEmbed>` an `<iframe>`; both accept native passthrough props.

```tsx
import { TaktBadge, TaktEmbed } from '@vskstudio/takt-solid'

;<TaktBadge domain="example.com" variant="d" glyph="dash" />
;<TaktEmbed domain="example.com" theme="dark" />
```

**`<TaktBadge>` props**

| Prop      | Type                                       | Default  | Description                              |
| --------- | ------------------------------------------ | -------- | ---------------------------------------- |
| `domain`  | `string`                                   | —        | Site identifier whose badge to render.   |
| `variant` | `'a' \| 'b' \| 'd'`                        | core     | Badge variant.                           |
| `glyph`   | `'unplug' \| 'dash' \| 'off' \| 'eyeoff'`  | core     | Badge glyph.                             |
| `lang`    | `'fr' \| 'en'`                             | core     | Badge language.                          |
| `host`    | `string`                                   | —        | Override the public host serving the SVG.|

The badge `alt` defaults to `"takt"` but can be overridden via passthrough. It also sets `loading="lazy"` and `decoding="async"`.

**`<TaktEmbed>` props**

| Prop     | Type                          | Default | Description                               |
| -------- | ----------------------------- | ------- | ----------------------------------------- |
| `domain` | `string`                      | —       | Site identifier whose embed to render.    |
| `theme`  | `'light' \| 'dark' \| 'auto'` | core    | Embed theme.                              |
| `lang`   | `'fr' \| 'en'`                | core    | Embed language.                           |
| `host`   | `string`                      | —       | Override the public host serving the page.|
| `width`  | `number`                      | `404`   | Iframe width.                             |
| `height` | `number`                      | `264`   | Iframe height.                            |
| `title`  | `string`                      | `takt`  | Iframe title.                             |

The embed `<iframe>` is hardened: it ships with `sandbox="allow-scripts allow-same-origin"` and a fixed `referrerpolicy="strict-origin-when-cross-origin"`, both wrapper-controlled and **not overridable** by a consumer. It also sets `loading="lazy"`.

For both widgets, the optional `host` prop must be an absolute `http(s)` URL (validated by core, which reduces it to its origin — path and query are dropped); an empty `host` means same-origin. `src` is wrapper-controlled and cannot be overridden.

For programmatic stats, `createStats` returns a typed public-API client:

```ts
import { createStats } from '@vskstudio/takt-solid'

const stats = createStats({ domain: 'example.com' })
const summary = await stats.summary({ period: '7d' })
```

## License

[MIT](./LICENSE)

---

### Links
- **Repository**: [github.com/taktlytics/takt-solid](https://github.com/taktlytics/takt-solid)
- **npm**: [`@vskstudio/takt-solid`](https://www.npmjs.com/package/@vskstudio/takt-solid)
- **Core**: [takt-core](https://github.com/taktlytics/takt-core) · [its wiki](https://github.com/taktlytics/takt-core/wiki)
