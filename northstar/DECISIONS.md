# NorthStar decision log

## 2026-12-20 · Branch ahold-interview: audit against the five-layer method

- **Define.** Tokens carry a tier (role, state, scale, chart, component, experimental, primitive). 20 roles are the everyday list. No token was renamed, removed or re-valued.
- **Build.** The nav reads in five layers: Tokens, Base components, Patterns, Sections, Layouts. Floorplans and dashboards share the Layouts group. Section families are named by purpose ("Circle charts" is now "Progress to goal"). Routes did not change.
- **Test.** Doc labels moved up from 10 and 11px. Footer and agent guide headings no longer skip a level. Five demo inputs got an accessible name.
- **Design.** With a brand on, doc section headings use the brand display face at weight 800. Component titles stay Open Sans in every brand. Figma component sets still do not use `font/display` (not done on this branch).
- **Ship.** Not shipped. This branch is not merged and not published. The roadmap page now shows a state on every item, and Figma-to-code token export is labeled unfinished.


Each entry: the problem, options rejected and why, what was tested, what shipped. Labels: Define, Build, Test, Design, Ship.

## 2026-11-12 · Agent-readiness cleanup of the Figma file

**Define.** An audit against the "Agent-Ready Design System" playbook (see `AGENT-READINESS-AUDIT.md`) found the code side ready for agents and the Figma side behind: 166 of 186 variables had no CSS name, 59 showed in every property picker, component text sat outside the text styles, 207 of 262 components had no description, and legacy styles and duplicate chart sets were still published.

**Build.**
- Web code syntax on 174 variables, taken from `css/tokens.css` with the same name mapping as `tools/token-drift.mjs`. Twelve have no CSS token (`accent/*`, `opacity/*`) and were left without one.
- Scopes on the 59 all-scope variables: colors to fills and strokes, font size and line height to their fields, opacity to opacity, motion, breakpoints and primitive colors to none.
- Text styles applied to 1,494 text layers in current components, only where the layer already matched a style exactly, so nothing moved. New style `Chart / Label` (Open Sans 11/16) matches the existing `--ns-type-chart-size` and `--ns-type-chart-line` tokens.
- Descriptions on 61 component sets, written from `agent/components.json` and the widget family list, each naming its `ns-` classes. Doc links added to the 21 Widgets sets.
- Hidden from publishing with a leading underscore, not deleted: 38 Legacy paint styles, the Legacy widget shadow, 13 Archive text styles, Button (Deprecated) and the four legacy chart sets. `Primitives / Colors` hidden from publishing.
- Nine component pages moved from Utilities into their sections. Legacy chart pages, Dashboards (original) and Chart kit moved to the end and prefixed "Archive · ". `tools/figma-sync-check.mjs` skips that prefix.

**Rejected.**
- Code Connect: needs a Figma Organization or Enterprise plan; this file is on Pro. Code syntax plus descriptions with class names is the substitute.
- Storybook and a Tailwind plus shadcn rebuild: the docs site already does the catalog job with visual, behavior, accessibility and fit checks, and the framework-free CSS already works for agents.
- Deleting legacy styles and sets: hiding keeps every old instance intact and is reversible.
- Renaming properties now (Severity, Information, Avatar, booleans built as variants): the spec frames and `js/specs.js` quote these names, so a rename belongs in a batch that also regenerates the specs.

**Test.** `node tools/figma-sync-check.mjs` reports no drift after the changes. Spot screenshot of the Select set showed no layout shift.

**Ship.** Figma changes are in the file now. A backup copy of the Figma file was made first, and the live site folder was copied to a dated local backup, with git tag `live-2026-11-12` on `main`. Repo changes are on branch `claude/north-star-design-cleanup-b37580`, not merged.

**Open at the end of the first pass (resolved below).** 410 text layers in 35 sets use sizes with no style (bold 24/32 and 28/36 values, 11/14 labels): each needs a proposed token first. 17 Informers and Mini indicators have no description and no docs page. Property renames above. Raw fills and missing auto layout in Avatar, Tabs, Switch and the Widgets sets. Icon names (Restoraunt, stacks, two Tags) need the Figma names and `assets/icons` changed together.

## 2026-11-12 · Agent-readiness cleanup, second pass

**Define.** Close every item left open by the first pass, and make new worktrees start from `main` (`origin/HEAD` pointed at the old `northstar-product`).

**Build.**
- `git remote set-head origin main`, so new worktrees are cut from current code.
- Text: three new styles that copy the CSS chart header exactly (`Chart / Value` 700 28/36, `Chart / Value small` 700 24/32, `Chart / Label small` 11/14). Toast, Switch, Tag, Command palette, Pagination, Progress and the chart parts now use the style that matches their CSS. Tag Medium was pinned back to 36px after the style grew it to 40.
- Color: every raw or legacy-style color in current components is bound to a semantic variable. Real defects fixed on the way: Link labels and Toast actions were black, Tabs selection was purple instead of `interactive/primary`, Line and Sankey charts had black outlines (35 removed), and Alert banner used solid fills and the deprecated Button. Alert banner now matches `.ns-alert`: status tint, status icon, primary title, secondary body.
- Layout: Tabs are auto layout with equal-width tabs and a stretching underline. This also fixed a first tab that was clipped at x = -37.
- Properties: Checkbox, Radio button and Switch have one `State` (Default, Hover, Disabled), their checked or selected variant, and a `Show label` boolean. The bare controls moved to private sets (`_Checkbox / Control`, `_Radio button / Control`, `_Switch / Control`) because the labeled variants are built from them. 44 instances across the file were moved to the labeled variant with the label off. Notification `Severity` and Alert banner `Type` are now `Status`, Toast `Information` is `Info`, Avatar `Avatar` is `Content`. Spec frames, `js/specs.js` (edited in place) and the docs axes were updated to match.
- Tokens: six `--ns-opacity-*` tokens added to `tokens.css` to match Figma; the seven disabled rules now use `--ns-opacity-disabled` (0.4, previously 0.45, 0.4 or 0.35). `accent/*` variables point to the matching `--ns-*-500` primitives. All 186 variables now have Web code syntax. Typed token counts moved from 225 to 231.
- Archive: Informers and Mini indicators (18 components, no docs page, replaced by Widget / Informer) moved to "Archive · Informers & Mini indicators" and hidden from publishing.
- Icons: Restaurant (was Restoraunt), Stacks, Avalanche AVAX, Bookmark (second "Tag"), Log in (was "Frame"), 24 hours (was "24"). Figma names, file names and `manifest.json` changed together.
- Chat: component set on a new Chat page (State: Conversation, Empty, Thinking, Error), built on the same tokens as `.ns-chat`, plus spec frame 4760:2095 and its Spec tab. `js/components.js` links it.
- `figma-sync-check` ignores private sets whose names start with `_` or `.`.

**Rejected.**
- Auto layout on Avatar, Switch, Slider and Radio internals: the shapes overlap on purpose (handle on track, status dot on avatar). Text input focus frames overlap their ring the same way.
- Re-running `figma-spec-extract` over the six edited spec frames: it flattened the hand-written state matrices, so those entries were edited in place instead. New frames (Chat) still use the extractor.
- Styling Avatar initials (7 to 9px, scaled with the avatar) and the Number stepper glyphs: they are icon-like and scale with their container, not type.

**Test.** `node tools/check-all.mjs`: all 11 checks pass, including the online Figma drift check in strict mode and the visual baselines. Every visual change was screenshotted on a dark surface in Figma.

**Ship.** Not published. Branch `claude/north-star-design-cleanup-b37580`. The portfolio case study page types the token count; it was not on this machine during the check and needs 225 changed to 231 when it is published.

## 2026-11-12 · New-screen test (playbook step 6)

**Define.** Prove the system is agent-ready: an agent with no context builds a screen it has never seen, from a Figma frame, using only the agent files.

**Build.** A new frame was composed in Figma from NorthStar instances on page "_Agent test · new screen": "Team members · settings" (4762:2541), with breadcrumb, header actions, info alert, tabs, search and role filter, a selectable table with a bulk bar, a plan card and a seats meter. The bulk "Remove" button was left primary on purpose, against the rule that destructive actions use danger. A fresh Sonnet agent got the frame and was allowed to read only `agent/*`, `llms.txt`, `css/tokens.css`, `css/components.css` and `tools/agent-check.mjs`.

**Test.** Output: `tests/agent-screens/team-members.html`. `agent-check`: 43 ns- classes, 17 tokens, clean. No raw colors, no script. Rendered at 1280 it matches the frame's layout and content closely. The agent followed the rules over the frame where they disagreed: Remove became `ns-btn--danger` with a confirmation modal, and status used `ns-dot` in table cells. It also added a "Sample data" line and an accessible table caption.

**Findings (verified):**
- `agent/northstar.md` is 233 KB (2,833 lines). It does not fit one read, so the agent had to grep. It needs an index at the top or one file per component.
- Floorplans and patterns are links to the website, with no markup. There are no page-layout classes, so the agent wrote its own page, body and toolbar CSS. This was the biggest gap.
- Docs and CSS disagree: `ns-alert--default` is documented but not defined; `ns-btn--tertiary` is styled the same as outline, though the docs call it a text button; several component token lists still name primitives or stale values (Alert, Tabs, Button, Select, Progress gradient); `.ns-table-bar.is-batch` and `ns-modal-backdrop` are undocumented; the dark theme value is never stated.
- Behavior has no markup-only story: the checker forbids `<script>`, but the docs' tabs, modal, sort and select-all hooks need `js/`. The agent used the native `popover` attribute for the modal.
- Figma and code differ on Search (Figma rectangle, code pill), Select (Figma border), table header style, card eyebrow and radius, progress track, breadcrumb link color and tab glow.

**Ship.** Results recorded here; the fixes above are open.

## 2026-11-12 · Fixes from the new-screen test (no visual change)

**Define.** Close the gaps the first agent run found, without changing anything a visitor sees on the site.

**Build.**
- `agent/northstar.md` is now an index (33 KB, was 233 KB): rules, layout, templates, a component table and semantic tokens. Each component has its own file in `agent/components/`, each pattern its own in `agent/patterns/`. The exporter removes orphaned files.
- New layout classes in `components.css`, unused by the site: `ns-app` (`--no-nav`, `__nav`, `__main`), `ns-page-head` (`__text`, `__eyebrow`, `__title`, `__desc`, `__actions`), `ns-stack`, `ns-cluster`, `ns-split`, `ns-columns`, `ns-body`, `ns-field--grow`, `ns-visually-hidden`, `ns-card__eyebrow`. The modifiers `ns-alert--default` and `ns-alert--accent` are now defined with the same values as the base alert.
- Four runnable templates in `agent/templates/` (analytical list, object detail, settings form, dashboard). They are checked in `check-all`.
- Docs corrected to match the CSS: 22 token-list entries that named primitives or old values, the tertiary button description, the dark theme value, `is-batch`, `is-selected`, the modal backdrop, and the progress `--_v` hook. A Behavior section explains that NorthStar ships markup and CSS, not a script.
- Figma matched to the code: fields (borderless, 4px corners, search as a pill), card (8px corners, overline eyebrow), progress (bare 6px track), alert (4px corners), table header (overline) and status cells (ns-dot style), breadcrumb (teal links, primary current page), tab underline (no glow).

**Rejected.** A standalone behavior script pulled out of `js/ui.js`: that file mixes component behavior with docs demos, so extracting it would risk changing the site. Restyling the tertiary button: it would change about 35 buttons on the site.

**Test.** A pixel comparison of the live site and the new build at 1440px, on 12 pages including the dashboards index and three dashboards, found 0 changed pixels. `check-all`: 12 of 12 pass. A second fresh Sonnet agent rebuilt the same frame from the new files: 0 lines of custom CSS (the first run wrote its own page CSS), 14 tool calls (was about 20), and a clean checker run. It copied most of the screen from the templates. Its remaining notes (no-nav shell, body margin, aside width, toolbar field width, hidden caption, confirm pattern, `--_v`, tab panel ids) were fixed in the same pass.

**Ship.** Published with this commit.

**Open.** A real behavior script for agents, and the type scale: the CSS `--ns-type-h1`..`h6` sizes are a different scale from the Figma Heading styles (CSS h2 is 60px; Figma Heading / H2 is 24px).

## 2026-11-12 · Behavior script for agent-built pages (no visual change)

**Define.** Agents could write correct NorthStar markup but not make it work: the docs site's behavior lives in `js/ui.js`, mixed with docs-only demo code, and the checker rejected any script.

**Build.** `js/ns-behavior.js`, a standalone file (no dependencies) that wires the documented markup: tabs with panels, menus, radio groups and segmented controls, tree view, dropdown, popover, modal (open by id, focus trap, Escape, backdrop and data-close, focus return), dismiss, table selection and sorting, pagination, stepper, slider, textarea counters, combobox, command palette and toasts. It fires ns:* events for apps and exposes `NorthStar.toast`, `openModal`, `closeModal`, `sortTable`, `selectTab`. It changes no styles. The docs site does not load it; `js/ui.js` is untouched. `agent-check` now allows exactly one script, `js/ns-behavior.js` by src, and still rejects inline scripts and any other file. Two CSS rules let markup keep closed things in the page: `.ns-modal-backdrop[hidden]` and `[role=tabpanel][hidden]` now hide (the site never sets either). Templates load the script; the analytical list gained a confirmation modal and sort and selection hooks, and object detail has three linked tab panels. Agent docs gained a Load the behavior script rule plus modal and tabs notes (the docs-site `icon-btn` close button is replaced by `ns-btn ns-btn--ghost ns-btn--icon` in agent markup).

**Rejected.** Moving the site onto the new script: it would mean rewiring `js/ui.js` and its demos, a change to how the site behaves, which was out of scope.

**Test.** `tools/behavior-script-check.mjs` builds a page from the markup in `agent/components.json` and runs 49 interaction checks in headless Chrome. All pass, and a deliberately broken script failed 3 of them. It runs in `check-all`. The templates were also driven in a real browser: sort, the modal opening with focus inside, Escape returning focus, selection counts and tab panels. A pixel comparison of 12 site pages (tabs, modal, table, combobox, command palette, tree, alert, a floorplan, home and dashboards) against the live site found 0 changed pixels. `check-all`: 13 of 13 pass.

**Ship.** Published with this commit.

## 2026-11-12 · Type scale: Figma styles linked to the CSS tokens (no visual change on the site)

**Define.** Figma's text styles Heading / H1 to H4 (32, 24, 20, 16px) share names with the CSS tokens `--ns-type-h1` to `-h6` (72, 60, 48, 28, 24, 20px), a different, larger display scale. No text style was linked to a type variable, so Dev Mode and agents could not tell that Heading / H3 is `h6`, not `h3`.

**Build.** In Figma, every product text style is linked to the type variables it equals (size, line height, and tracking for Overline) and carries a description naming its CSS tokens. Two variables were added to mirror existing CSS tokens: `font-size/chart` and `line-height/chart`. Overline was the one real disagreement: Figma 10/14 with 1px tracking against code 10/16 with 1.5px. Figma now matches the code, which made Command palette and Card 2px taller in Figma. The two scales are documented in `tokens.css` (a comment), `STYLE-RULES.md` and the agent guide's new Type scale rule.

**Rejected.** Renaming or resizing the CSS `h1` to `h6` tokens to match Figma: the site's Typography page and about 20 components use them, so it would change the site. Adding new CSS heading tokens (32/40 and 24/32): the site counts its tokens live, so the home counter and token reference would change. Renaming the Figma styles: linking and describing them removes the ambiguity without breaking anyone's habits.

**Test.** Pixel comparison of Home, Typography, Tokens and Dashboards against the live site: 0 changed pixels. `check-all`: 13 of 13 pass.

**Open.** Heading / H1 (32/40) and the 32px line under Heading / H2 have no CSS token. Closing that means adding tokens, which changes the visible token count from 231.

## 2026-11-15 · Agent surface pass: one rules file, token decisions, state templates (no visual change)

**Define.** Agents had three gaps: rules split across CLAUDE.md, STYLE-RULES.md and notes outside the repo; duplicate tokens with no stated preference (`--ns-background-*` against `--ns-layer-*`, `--ns-viz-*` against `--ns-chart-series-*`, `--ns-widget-bg` and `--ns-chart-track` as aliases); and no templates for sign-in, empty, loading or error screens.

**Build.** `design-rules.md` is now the first read: source of truth and sync rules, token tiers, naming for new tokens, do-nots and the style rules. `STYLE-RULES.md` stays and points to it. The agent export gained a "Which token to use" table (one token per task) and a "Deprecated for new work" list, and `agent/tokens.json` entries carry `deprecated` and `use`. `tokens.css` has comments beside the six deprecated tokens; no values changed. Four templates added: sign-in, empty state, loading state, error state, built from existing classes only (skeletons use `&nbsp;` for height, so no inline style). `README.md` now says code first. `AGENT-READINESS-AUDIT.md` is marked historical. The long dated working history moved out of memory into a private archive (not in this public repo). The deleted-Vercel-project folder was moved to ~/ARCHIVE/_backups/northstar-vercel-deleted-2026-11-15/.

**Rejected.** Deprecating every `--ns-layer-*` token: `layer-03` and the hover and selected variants have no equal in `--ns-background-*`, and the `.ns-layer` classes use them. Deprecating `--ns-viz-3..7`: there are only five chart series, so they have no replacement. Deprecating `--ns-chart-label-text` or `--ns-widget-muted`: the values differ.

**Test.** Pairs measured in `tokens.css` per mode. `layer-02`, `widget-bg` and `background-elevated` are equal in dark and light; `layer-01` equals `background-surface` in dark only. Preferred token is the one `components.css` uses most. Templates pass the templates check. The visual check passes without `--update`.

**Ship.** Not committed, pushed or deployed. Left uncommitted for review.

## 2026-11-15 · Tuned tones become primitives

**Define.** 51 Semantic / Colors variables held a raw value in at least one mode, so an agent reading Figma saw hex where it should see a role-to-primitive chain.
**Build.** 33 mode values that already equaled a primitive now alias it. 39 tuned tones (contrast-tuned navies, lavenders, status darks, danger sets, chart tones) became named primitives in code and Figma with the same names: navy/980 to navy/800, lavender/50 to 300, blue/50, 300, 400, 600, purple/200, 350, green/700, 800, yellow/800, red/300, 700 to 950, crimson/600 to 800, scarlet/600 to 800, periwinkle/600, cyan/500, teal/600 to 800, violet/400, persian/400, charcoal/900. Each has WEB code syntax, no picker scopes, and a "use through a semantic token" description. 52 more mode values alias them. Rejected: leaving them raw (agents copy hex) and snapping them to the nearest existing primitive (changes contrast that was tuned for AA).
**Test.** Values are identical, so token drift, visual and a11y checks are unchanged. Token count is 270 (was 231); index.html and the case study counter were updated.
**Design.** Only the alpha tints (hover, status backgrounds, ghost hover) stay raw: a Figma alias cannot change opacity.
**Ship.** Figma edited in place. Not deployed.

## 2026-11-16 · Seven chart gaps, from the Bklit UI list

**Define.** Bklit UI (open source, MIT, github.com/bklit/bklit-ui) is a chart registry for shadcn/ui. Held against its chart list, NorthStar's chart components (22) had no stacked area, composed (bar plus line), profit and loss, map, live or brushing chart, and no shared way to annotate a plot. Headline numbers were the last open item in chart motion.

**Build.** Seven chart descriptions in `js/charts.js`, each drawing all five sizes from one `prims` function like every other chart: Area (stacked), Composed (two scales), Profit and loss (split at zero), Choropleth (US tile grid, five steps plus no data), Live line (one tick a second, Pause button), Annotated line and Brush (the plot is a range slider). Overlay helpers in `NS.chartKit.H`: `span`, `band`, `rule`, `deadline`, `trend`, `projection`, `marker`. A new `da` property on path primitives draws dashes. `js/viz.js` counts headline numbers up once as their chart arrives (`.ns-chart__value`, `.ns-w__value`, `.bt__value`), holding the final width so the trend never shifts. Docs entries in `js/components.js` with `figma: null` (waiting for a sync).

**Rejected.**
- Installing Bklit: it needs React 19, Tailwind, shadcn, Base UI and Motion. NorthStar is framework-free with no build, and React working apps were rejected on 2026-11-08. No Bklit code was copied; only its list of chart types was used as a reference.
- A geographic map: needs map data and does not draw in Figma as plain shapes. The tile grid keeps small states visible.
- Sparkline as a chart component: it already exists as `NS.dash.spark`.
- Stopping live updates under reduced motion: the update is new data, not decoration. The Pause button covers WCAG 2.2.2, and compact sizes (no room for a button) never update.

**Test.** Chart, accessibility, behavior, parity and fit checks pass. The visual check with the seven new components filtered out shows no change on the 334 existing tiles; baselines were then updated because new tiles shift the 48-tile pages. Brush tested by keyboard (pan, resize, Home, End, three-month minimum) and pointer; live ticks once a second and stops on Pause; counted values end on the exact original text.

**Design.** Profit and loss uses status success and error on purpose (a result, like Candlestick), with position above or below zero carrying the same meaning. Dashed always means not measured.

**Ship.** Committed on branch `chart-gaps`. Not merged, pushed or deployed. Before publishing: the case study counter says 58 components (now 65), and the Figma builder needs `da` (dash) support when these sets are synced.

## 2026-11-20 · Brand and Advertising module, Phase 1: plan and eight directions (exploration only)

**Define.** One brand pack (logo, one to three seed colors, an optional display face, copy strings) should rebrand the docs, components, charts, dashboards and an ad campaign. Phase 1 had to prove that on a side page and show eight campaign directions to pick from, each as a feed ad, a square and a docs page header, in NorthStar and in one invented second brand. Six defaults shown on 2026-11-20 were not changed, so they are in force (listed in `explorations/brand-directions/plan.html`).

**Build.** `explorations/brand-directions/` only; nothing in the published site, the shipped tokens or Figma changed. `brand.js` is the pack format and a generator: it works in OKLCH, re-values existing semantic tokens per theme, moves a seed's lightness until its pair holds WCAG 2.2 AA and logs each move. `directions.js` renders the eight directions from live parts (tiles and charts from `js/dashboards.js`, components from `css/components.css`, the logo slot), so no artboard is a screenshot. Easting is the invented demo pack: vermilion, survey green and ochre seeds, Besley as the display face, the map triangulation symbol as the mark. Directions: Assembly, Seam, One tile, Fan deck, Line map, Spec plate, Broadsheet, Small.

**Rejected.**
- Dashboard JPGs in the ads: they cannot follow a brand pack.
- New color tokens for brand: a pack re-values the existing roles, so names, tiers and the Figma mapping hold.
- Regenerating NorthStar from seeds: the shipped set is hand-tuned and stays the reference pack.
- A web reference for the showpiece: every direction takes its references from outside web design, named on the page and not shown.
- The three-direction stop for the Easting identity: it is a prop for the swap, not a deliverable.

**Test.** Measured on the live page: 14 contrast pairs per brand and theme. Easting passes 14 of 14 in Dark and Light after the generator moved 3 and 4 seeds. Shipped NorthStar passes 14 of 14 in Light and 13 of 14 in Dark: `interactive-primary` on `background-primary` is 2.95:1 against a 3:1 target (reported, not changed). No script errors; no horizontal scroll at 375, 768 or 1440; the brand and theme switches work from the keyboard with a visible focus ring. `node tools/check-all.mjs` was not run: no shipped file changed.

**Design.** Found while building: themes hang off `:root`, so a second theme on part of a page needs every token written onto it (the scope helper does this); the tile sheen is heavy on pale tiles, so light packs set it to 5 percent; Besley draws its tabular zero light, so display numerals do not ask for tabular figures. Proposed tokens waiting for a yes: `--ns-font-display`, `--ns-type-display-weight`, `--ns-type-display-tracking`.

**Ship.** Not committed, pushed or deployed. Lives in the `brand-module` worktree. Waiting on the direction pick.

## 2026-11-22 · Audit fixes (code side)

**Define.** An audit measured the system against `design-rules.md` and against the live Figma variables. Values matched Figma, but the code broke some of its own rules and two lints had blind spots. This pass fixes what the rules already decide. Anything that needs a new token or a design choice is listed under Design and left alone.

**Build.**
- High Contrast block: 55 raw hex values now alias the primitive they equal (no value change), the same way Dark and Light do.
- `status-info` in High Contrast is `blue-300` (5.45:1 on the background; `blue-500` was 2.95:1). Dark made the same move earlier.
- `viz-1` in Light is `teal-700`, the same as `chart-series-1` (3.24:1 on a white tile; `teal-600` was 2.96:1).
- Dark `elevation-04` lost its 40px blue glow (rule: no glow, no colored shadows).
- `widget-radius`, `chart-bar-radius`, `widget-pad` and `type-chart-title-size` alias the token they equal (no value change).
- Slider: Firefox gets the focus ring and the same 16px thumb as WebKit.
- Dropdown trigger height is `density-control` (40px, was a fixed 42px). Pagination and the small input use `density-control-sm`, so they follow compact density.
- 37 px sizes inside the `font` shorthand now use `--ns-type-*-size` (and the matching line token where the pair is a token pair). No value change.
- The five `--ns-gradient-*` tokens are marked deprecated for new work in the agent files (docs-site decoration only).

**Test.** `tools/style-lint.mjs` now reads px sizes inside the `font` shorthand; it also checks weight 800, raw z-index and raw durations; one fluid docs heading is listed in `tokens/style-allow.json`. `tools/token-drift.mjs` now also compares font weights, letter spacing, opacity and layout. The snapshot `tokens/figma-variables.json` was refreshed from a full live dump (222 variables; it had 197). Token lint baseline lowered from 194 to 146.

**Design.** The owner then said to settle the open items for the good of the system (2026-11-22):
- **Weight.** 800 is the display weight: `h1`, `h2`, KPI values and dashboard numerals, 24px and up. Four uses below 24px dropped to 700. The lint enforces it.
- **Radius.** Controls use `radius-sm`, as the rule said: button, combobox, stepper and segmented moved from `radius-md`. A segmented button steps down to `radius-xs`.
- **Fields.** One recipe (borderless `field-bg`, decided 2026-10): combobox and stepper now match the input. High Contrast draws the field edge.
- **Disabled.** Two recipes by kind, written into the rules: actions recolor, fields and selection controls fade. The dropdown trigger now matches the button.
- **New tokens (19, count 270 to 289).** `z-tooltip` to `z-modal` (7, the values already in use), `duration-delay` and three `duration-loop*` (typing dots moved from 1.2s to the 1.4s loop), `type-heading1-size` and `-line` (32/40, the Figma Heading / H1), a numeral scale `type-numeral-mega` to `-md` (5), `density-control-lg` (48px, 40px compact).
- **Sizes snapped to the scale.** 26px to `h5`, 18px to `h6`, 15px to `body2`.
- **Chart colors.** Dark `viz-4` is `blue-400` and `viz-7` is `persian-400`, the move `chart-series-2` and `-4` already made. Light `viz-3` and `viz-5` stay as they are: see Rejected.
- **High Contrast.** `interactive-primary` is `blue-400` (3.8:1, was 2.95:1); `background-shell` and `field-bg` are black like the other surfaces.

**Rejected.**
- Darker Light values for `viz-3` (`yellow-800`) and `viz-5` (`green-700`): tried and reverted. Both tokens also fill color-block tiles under dark text, and the darker fills dropped that text to 3.2:1 and 3.75:1 on 18 dashboard elements. As chart marks on a white tile they are still 1.95:1 and 1.32:1; fixing that needs separate mark tones, not a darker fill.
- Removing duplicate tokens (`border-subtle-01`, `text-accent`, `font-ui`): shipped names are never removed. `font-ui` is marked deprecated in the agent files.
- Deriving the status tints from each theme's status color: the light tints use the brighter hue on purpose; a dark hue at low alpha turns muddy.
- Tokens for off-scale spacing in the dashboards (6, 18, 22, 38px): snapping them moves 24 layouts. The lint baseline tracks them.
- A border on fields in Dark and Light: the borderless field is an earlier decision. Its edge is below 3:1 against the surface; that stays an open accessibility item.

**Ship.** On branch `audit-fixes`, not merged, pushed or deployed. Published 2026-11-22 (main db8510e). Synced to Figma the same day on the owner's word: the seven changed values now alias their primitives, 18 new variables were added (z-index, loop durations, heading1 and the numeral sizes; `density-control-lg` stays code-only like the other density tokens), Heading / H1 is linked to `heading1`, and six sets were edited in place: Button, Icon button, Combobox, Number stepper, Segmented control and Dropdown trigger. Before the sync those sets used 8px or 6px corners in Figma; none of the checks compares component radius. The snapshot was refreshed and checked against the live file by hash, so `tokens/drift-allow.json` is back to the spacing notes only. Not synced: the weight changes on four small labels and the Figma Elevation styles, which match neither theme.

## 2026-11-22 · Component drift check and the rest of the Figma findings

**Define.** The audit sync showed that six Figma sets had 8px or 6px corners while code had 6px, and every check passed, because the checks compared variables and never the components that use them. The remaining Figma findings were also open: variables without descriptions and Elevation styles that matched neither theme.

**Build.**
- `tools/component-drift.mjs` renders each control from `tokens/component-map.json` with the shipped CSS in headless Chrome and compares radius, height, fill and border with a Figma snapshot, `tokens/figma-components.json`. It also flags a Figma fill that is a raw color or a primitive, and a typed radius. `--figma-script` prints the read-only script that refreshes the snapshot through the Figma MCP. 19 controls are mapped: button sizes and hierarchies, icon button, text input sizes, combobox, number stepper, segmented control, dropdown trigger, and three disabled states.
- It runs in `check-all` and in the pre-commit hook when `css/tokens.css`, `css/components.css` or the map changes.
- The check found more than the audit had: the secondary button (Figma had a bordered surface fill), a 36px Medium input, a 32px combobox, a 42px segmented control, dropdown triggers filled with a primitive, and disabled buttons at reduced opacity. All were fixed in Figma, in place.
- Fields were missing `box-sizing: border-box`, so on a page without the docs site's reset an input was 42px tall and wider than its container. Fixed in `css/components.css`; the docs site is unchanged.

**Design.**
- Text input has three sizes that match the button: Small 32px, Medium 40px (the default), Large 48px. Medium was 36px in both Figma and code, smaller than the default it was named after.
- `border/default` gained the frame fill scope in Figma, because the code uses it as the disabled fill.
- Elevation in Figma: `Elevation/01` to `/04` hold the dark values and `Elevation/Light/01` to `/04` the light ones, each a shadow plus a 1px ring bound to the border variable. An effect style cannot change with the variable mode, and a mode-aware version would need eight new tokens.
- All 114 variables without a description now have one.

**Rejected.** Removing the `_Legacy` paint styles and `_Archive` text styles: the leading underscore already hides them from publishing, and the rule is to archive, never delete.

**Test.** Component drift: 19 controls, no differences. Token drift: tokens match Figma.

**Ship.** Published 2026-11-22. The spec pass followed the same day: 36 annotation texts were edited in place in seven Figma spec frames (Button, Icon button, Text input, Combobox, Number stepper, Segmented control, Dropdown). Combobox, Icon button, Number stepper and Segmented control were then re-extracted with `tools/figma-spec-extract.mjs`; a dry run showed only the edited strings changed. Button, Text input and Dropdown are curated entries the extractor would flatten, so `js/specs.js` was edited for them directly, and the Button state tables were rewritten from the live set (they still listed a purple pressed fill, Inter and 38px heights). In Figma, disabled fields (Text input, Combobox, Number stepper) now bind opacity to `opacity/disabled`; they were 70% and 45%. Not touched: the Text input bindings row that still lists primitives for placeholder and text colors, and Icon button's secondary hierarchy, which no check compares yet.

## 2026-11-22 · Seven charts synced to Figma; chart builder fixed

**Define.** Area, Composed, Profit and loss, Choropleth, Live line, Annotated line and Brush existed in code since 2026-11-16 with no Figma set and no spec frame, so the online Figma check failed. The stored builder (`nslib/lib` in the file's shared plugin data) could not draw dashed strokes or the overlay helpers these charts use.

**Build.**
- Builder: added the overlay helpers from `js/charts.js` (span, band, rule, deadline, trend, projection, marker), dashed strokes (`da`), and round-ended arcs drawn as a stroked centre line, as the site does.
- The seven definitions were appended to `nslib/defs` as the exact source text (same length and hash as lines 371 to 532 of `js/charts.js`), then seven sets were built with `buildSet`, one page each after "Bubble chart": 4792:216, 4792:506, 4792:807, 4792:1292, 4792:1711, 4792:1980, 4792:2250. Each has five sizes, three properties, a description and a docs link.
- Seven spec frames were made with the stored spec builder in slots 53 to 59 (numbers 60 to 66) and extracted into `js/specs.js`. Spec tabs: 66.

**Test.** Before anything was written, each chart's drawing output for all five sizes was hashed in Figma and compared with the same hash from the code: 35 of 35 matched. The same check on the 21 older charts found three whose stored definition was older than the code (Bar, Funnel, Radial bar: round ends); they were replaced, and all 28 now match.

**Design.**
- Transparency is layer opacity, not paint opacity. A variable-bound paint loses its opacity inside an instance, so every chart instance showed solid fills (the Line chart spec specimen had a solid area). A mark with a transparent fill and a stroke is drawn as two layers. All 28 sets were redrawn in place with the stored updater; set and variant ids are unchanged.
- The Figma sets for Live line and Brush are still frames. The Pause button and the range slider live in code.

**Ship.** The online Figma check passes for the first time since the charts were added: 65 components, 66 spec tabs, no drift and no sync gaps.


## 2026-12-18 · Brands: multi-brand packs built into the system

**Define.** The owner asked for NorthStar to work as a multi-brand company template: the logo swaps easily, the color theme changes per business, and the structure (components, charts, dials, layouts) holds. He chose: build on the 2026-11-20 pack work, keep Easting and add one new invented brand, swap logo plus color plus display face, and mirror it in Figma as variable modes with an example page.

**Build.** `js/brands.js` (packs, the OKLCH generator, the logo slot, `NS.brand.set`), `tools/brand-build.mjs` (writes `css/brands.css` and `tokens/brands.json`), on and off buttons on the Brands page, a turn-off button in the header only while a brand is on (`?brand=` and a remembered choice), a Foundations / Brands page, and the 24 dashboard layouts load the brand files and take `?brand=`. Pellory is the new invented brand (health benefits; raspberry, teal and periwinkle seeds; Red Hat Display; a two-part P mark). One new token: `--ns-font-display`, default `var(--ns-font-sans)`; the 19 weight-800 display rules now read it. Token count 289 to 290.

**Rejected.**
- Generating colors in the browser at run time: a static file can be linted, read by an agent page with one attribute, and synced to Figma from the same values.
- Brand values for High Contrast: that theme exists for access and stays one set.
- The three display tokens proposed on 2026-11-20 (face, weight, tracking): one token (the face) does the job; weight and tracking stay as shipped.
- New color token names per brand: a pack re-values the existing roles.

**Test.** `tools/brand-build.mjs`: 14 of 14 contrast pairs pass for Easting and Pellory in Dark and Light. `check-all`: token lint, style lint, token drift, component drift, behavior, accessibility, visual (no pixel change with no brand set), templates and parity pass. Counts fails on one line on purpose until publish: the case study on the live site says 289 tokens. Looked at in a browser: docs and a dashboard layout in each brand, no script errors.

**Design.** Known limits: the home hero rays and a few dashboard page styles use palette colors directly, so they keep NorthStar blue or teal under another brand; docs copy still says NorthStar. The names Easting and Pellory were not checked against registered marks.

**Ship.** Committed on branch `brand-module`. Not merged, pushed or deployed.

**Changed the same day.** The owner said the brands must not be the main feature: NorthStar is the look, the others are extras to turn on and off. The always-visible header menu was removed (it also caused sideways scroll at 1280px).

**Figma, 2026-12-18 (on the owner's request for a Figma example).** Semantic / Colors gained four modes: Easting Dark, Easting Light, Pellory Dark, Pellory Light (seven in all). 44 roles per mode hold the generated values from `tokens/brands.json` as raw colors; the other roles copy the Dark or Light value. New STRING variable `font/display` (scope font family, `var(--ns-font-display)`): Open Sans in the three system modes, Besley and Red Hat Display in the brand modes. New page Brands (after Foundations) with the Logo component set (Brand = NorthStar, Easting, Pellory; fills on `text/primary` and `logo/star`) and the board "Brands example": Campaign command and Status wall cloned in NorthStar Dark, Easting Light and Pellory Dark. In those clones the tiles' pinned Dark mode was cleared so they follow the row; the source frames on Dashboard layouts v2 were not touched. Later the same day: `tokens/figma-variables.json` was refreshed from the live file and `tools/token-drift.mjs` now compares the four brand modes with `css/brands.css` (642 values). It found `chart/track` and `chart/target` wrong in the two brand Light modes (copied Light values where the CSS follows `widget-track` and `text-primary`); both now alias those roles in Figma. `tokens/figma-components.json` needed no refresh: no control in the component map changed. Not done: component sets do not use `font/display` (only the example titles do); the color-block tile on `accent/teal` stays teal in every brand.

## 2026-12-19 · Brands: leftover NorthStar colors under a brand

**Define.** With a brand on, the hero rays, the sidebar group highlights, color-block tiles and some dashboard page styles stayed NorthStar blue, teal or purple, because they read palette tokens directly (about 100 uses).

**Build.** The generator now also re-values the palette's brand hues per brand and theme: `blue-500`, `blue-700`, `sky-500` (action), `teal-500`, `cyan-400` (accent), `purple-500`, `violet-600`, `persian-500` (support and fourth series), `navy-900` (tile surface), and `status-info-bg`. The hero rays take the pack's seed colors and are rebuilt when the brand changes.

**Rejected.** Rewriting each of the uses to a semantic role: it would touch shipped NorthStar styles for no visible gain there, and any missed one would show again. Re-valuing green, yellow or red: those carry status.

**Test.** 14 of 14 contrast pairs still pass for both brands in Dark and Light. With no brand on, the visual check shows no pixel change.

**Ship.** Published 2026-12-19.

## 2026-12-19 · Brands: home film hidden under a brand

**Define.** The home page film card is a video of NorthStar, so under Easting or Pellory it showed the wrong brand.

**Build.** One rule in `css/site.css`: the film card is hidden while `data-brand` is set, the same way it is already hidden in Light. The hero copy keeps its column.

**Test.** Film shows with no brand on and is gone with Easting or Pellory. No sideways scroll at 1440.

**Ship.** Published 2026-12-19.
