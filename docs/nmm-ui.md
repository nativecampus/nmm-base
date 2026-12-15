# nmm-ui

`nmm-ui` is the default component library for NMM SPAs scaffolded from `nmm-base`.
It is the Native Media Manager 2.0 design system packaged as a React library:
tokens, primitives, a provider, and a white-label theme factory. It is styled
with CSS custom properties — `NmmProvider` injects the design tokens at runtime;
there is no stylesheet to import.

Every frontend depends on it; SPAs compose its exports rather than inventing their
own primitives. `native-ui` is the per-project alternative (`docs/native-ui.md`).

## Installation

`@nativecampus/nmm-ui` is released to the nativecampus Gemfury index. The template
reads the `@nativecampus` scope from Gemfury with a read token, through
`frontends/_template/.npmrc`:

```
@nativecampus:registry=https://npm.fury.io/nativecampus/
//npm.fury.io/nativecampus/:_authToken=${GEMFURY_READ_TOKEN}
```

`GEMFURY_READ_TOKEN` is set in the environment when `npm install` runs (it is in
`.env.example`; `set -a && . ../../.env; set +a` loads it from the repo's `.env`).
The template declares the library and its peer dependencies:

```json
"@nativecampus/nmm-contracts": "^1.1.0",
"@nativecampus/nmm-report-contract": "^1.0.2",
"@nativecampus/nmm-ui": "^10.1.0"
```

### Peer dependencies

`@nativecampus/nmm-ui` peers on React and on the two contract packages:

- `react@>=18`, `react-dom@>=18` (the template's React 19)
- `@nativecampus/nmm-contracts` and `@nativecampus/nmm-report-contract`, at
  `>=1.0.0 <2.0.0`

## Provider and theme

Wrap the app in `NmmProvider` to inject the NMM design tokens (see
`frontends/_template/src/App.tsx`):

```tsx
import { NmmProvider, Card, Button, StatusPill } from "@nativecampus/nmm-ui";

<NmmProvider>
  <Card pad={24}>
    <StatusPill status="in-progress" />
    <Button variant="primary">Advance stage</Button>
  </Card>
</NmmProvider>
```

`NmmProvider` accepts white-label overrides directly via its `theme` prop. Options:
`colorScheme` (`light`, the default, `dark` or `system`), `injectTokens` (default
true) and `nonce` (for a strict Content-Security-Policy). No webfont is loaded.

For white-label SPAs that re-skin the panel, `createNmmTheme` deep-merges
`CustomThemeOptions` (partial `colors` / `radii` / `fonts`) onto the defaults and
returns a resolved `NmmTheme` — see `frontends/_template/src/nmm-ui-theme-example.tsx`.

A theme that sets component tokens (`tokens`, such as `--btn-primary-background`)
also gives the extended stylesheet. Without it the provider injects nmm-ui
5.2.0's stylesheet, whose rules state their values and read no component token:

```tsx
import { extendedStylesheet } from "@nativecampus/nmm-ui/extended";

const theme: CustomThemeOptions = {
  extended: extendedStylesheet,
  tokens: { name: "app", light: { "--btn-primary-background": "#111111" } },
};
```

## Available components

The package carries its README: after `npm install` it is at
`node_modules/@nativecampus/nmm-ui/README.md` in the folder the install ran in,
and its "Exports" lists
every component, hook and theme function of the installed version and the
package's other entry points. It comes from Gemfury with the package, so the read
token is all a developer needs to read it.
