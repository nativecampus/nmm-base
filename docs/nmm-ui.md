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

`@nativecampus/nmm-ui` 10.1 exports:

- **Provider:** `NmmProvider` (alias `Nmm`), `useNmmDark`; props `theme`, `colorScheme`, `injectTokens`, `nonce`
- **Theme:** `createNmmTheme`, `extendTheme`, `defaultTheme`, `themeToCssVars`, `themeTokensCss`, `unknownThemeTokens`, `readsThemeToken`, `getCustomColor`, `getCustomRadius`, `ThemePicker`; types `NmmTheme`, `NmmThemeTokenSet`, `ThemeTokens`, `CustomThemeOptions`
- **Category colours:** `CATEGORY_COLOURS`, `CATEGORY_TEXT`, `categoryColour`
- **Layout:** `Stack`, `Inline`, `Band`, `Surface`, `Measure`, `EditorLayout`, `CanvasControls`, `ColumnToggle`, `useEditorColumns`
- **App shell:** `AppShell`, `TopBar`, `TopBarSpacer`, `Brand`, `BrandTile`, `Sidebar`, `SidebarSection`, `SidebarFooter`, `SidebarToggle`, `UserMenu`, `WorkspaceBar`, `WorkspaceBarQuery`, `PageContainer`, `PageHeader`, `Section`, `SectionLabel`, `Divider`
- **Sign-in pages:** `AuthPage`, `AuthWait`
- **Navigation:** `NavLink`, `TextLink`, `TabBar`, `Tab`, `Breadcrumbs`, `ActionMenu`, `MenuItem`, `MenuDivider`
- **Primitives:** `Button`, `ButtonLink`, `Chip`, `StatusPill`, `Pip`, `NumberedPip`, `SalesPill`, `DiffTag`, `TypeIcon`, `Avatar`, `AvatarStack`, `KbdKey`, `CountBadge`, `Toggle`, `Card`, `Spinner`, `ControlStatus`
- **Forms:** `Form`, `FormField`, `FormRow`, `FormStack`, `FormActions`, `Input`, `Textarea`, `Select`, `MoneyInput`, `MoneyRangeInput`, `Checkbox`, `Radio`, `Segmented`, `SearchInput`, `FilterChip`, `Picker`, `ColumnsPicker`, `OptionSearch`, `UploadPicker`, `ImageTile`
- **Fields:** `FieldControl`, `FieldValue`, `FieldList`, `FieldRow`, `InlineEdit`
- **Data:** `DataTable`, `Cell`, `OpenLink`, `TableCard`, `TableToolbar`, `FilterBar`, `Pagination`, `SectionHeader`, `StatTile`, `StatGrid`, `StackedBarRow`, `CompletionMeter`, `ActivityFeed`, `FigureTable`, `FactStrip`, `DetailShell`, `DetailHero`, `DetailList`, `DetailRow`, `SchemaDiffCard`, `Image`, `BrandMark`, `Swatch`
- **Records:** `RecordHeader`, `RecordList`, `ConditionEditor`, `ProblemList`, `Problem`, `RoleList`, `RoleRow`, `ItemList`, `ItemRow`
- **Choices:** `ChoiceRequirement`, `ChoiceSummary`
- **Documents and conversation:** `FilePreview`, `Gallery`, `VersionList`, `FileList`, `LinkList`, `CommentComposer`, `CommentThread`, `ThreadList`
- **Workflow:** `StatusStepper`, `ConditionRow`, `FsmState`, `FsmEdgeRow`, `StageList`, `StageItem`, `StageBoard`, `StageNav`, `StageNavItem`, `StagePanel`, `StageProgress`, `PanelSection`, `FactGrid`, `RequirementPanel`, `RequirementList`, `RequirementRow`, `RequirementMark`
- **Plans and offers:** `DayTile`, `DayTileGroup`, `OfferCard`, `OfferGrid`
- **Views and settings:** `ViewsSidebar`, `ViewsHome`, `ViewsList`, `SettingsLayout`, `Setting`
- **Toolbar:** `Toolbar`, `ToolbarItem`, `ToolbarDivider`, `ToolbarText`, `ToolbarField`
- **Overlays:** `Modal`, `Drawer`, `FloatingPanel`, `FloatingPanelGroup`, `Popover`, `Dropdown`, `Tooltip`, `ContextMenu`, `ConfirmDialog`, `FullScreen`, `Portal`
- **Feedback:** `Toast`, `Notice`, `UndoBanner`, `WarningBanner`, `EmptyState`, `Skeleton`, `Loading`, `FeatureIntro`, `FailureBoundary`
- **Dates:** `formatDate`, `formatDateRange`, `formatDateTime`, `formatRelativeDay`, `daysFrom`
- **Hooks/util:** `useDisclosure`, `useKbdShortcut`, `useColorScheme`, `cx`
- **Icons:** `Icon`, `ICON_NAMES`; type `IconName`
- **Stylesheets:** `tokenCss`, `preflightCss`, `componentCss`, `componentClassNames`, `systemCss` (raw strings and class names, for callers that inject them directly)

Other entry points:

- `@nativecampus/nmm-ui/extended`: `extendedStylesheet`, the stylesheet whose rules read component tokens (see "Provider and theme").
- `@nativecampus/nmm-ui/phosphor`: `phosphorIcons`, the Phosphor icon set, given to a theme as `icons: { set: phosphorIcons }`.
- `@nativecampus/nmm-ui/report`: the report views (`ReportView`, `ReportFrame`, `ReportBlockView`, `ReportFigure`) and their schema; `@nativecampus/nmm-ui/report/server`: `renderReport`.
- `@nativecampus/nmm-ui/design-system.css`: the Tailwind v4 `@theme` stylesheet, for an application's stylesheet to import after `@import "tailwindcss"`.
