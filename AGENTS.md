# prime-game-ui

The UI and UX design track of [prime-game](https://github.com/xperiaroco2/prime-game): research, wireframes, style
directions and, after a choice, the design system the game's Godot theme is built from. The plan and the wave reports
live on prime-game issue #150. The engineer runs the track and, for now, also answers as the designer. Chat follows the
human's language (Ukrainian); everything in this repo is English.

Read the sibling game's `AGENTS.md`, `docs/WORKSPACE.md` and release workflow for coordination.
The engineer leads the project and decides taste and scope. Speak Ukrainian with him. Keep repository work
in English. Check the actual checkout, issue comments and PRs before acting. Use the tools available in
this Codex session. Earlier client-specific scripts and launch settings are historical references.
Keep unrelated changes intact. Publish, comment, merge or tag only when authorized for that action.

## Hard rules
- **HTML-first, shown not named.** Every deliverable is an HTML page the engineer reviews on a phone as a private preview or a local file; its source lives in `pages/`. A style, a layout or a screen is presented as a picture or a page,
  never only as a name and a paragraph.
- **Godot-safe CSS** in every mock-up: only what Godot 4.7.2 `StyleBoxFlat`, `LabelSettings` and `Theme` can draw
  (solid fills, per-side border widths with one colour, per-corner radii, one shadow with no inset and no spread, one text
  outline). In the UI: no gradients, images, blur or filters, several or inset shadows, per-side border colours, dashed
  borders, `clip-path`, blend modes or pseudo-element decoration.
- **After the style choice, a DTCG tokens file is the single source of truth**; the Godot theme is generated from it in
  prime-game, never hand-copied.
- **Licences.** Every font, icon, sound or image has a verified licence recorded next to it (allowed: OFL, CC0, MIT, ISC,
  Apache-2.0, own work). Never another studio's screenshots or art in this repo: reference images stay in private pages.
- **Downloads.** Nothing is downloaded from the internet without the engineer's yes for that batch (name the files, the
  sources and the size). Web research reads HTML, JSON and text only, never a direct image, PDF or archive URL.
- **Trust and autonomy** (the engineer, 2026-10-03: free the human from needless cognitive load and let the agent decide
  what does not depend on the human's taste).
  - **Delivery.** Use a separate branch and PR, verify locally and check CI before release. Never push directly
    to main. Follow the current authorization and release process for merges and tags. Use a revert PR if needed.
  - **The agent decides alone and reports:**
    - technical choices;
    - applying the engineer's decisions;
    - small look adjustments that are easy to change later and keep the style's character (a pixel or two, alignment,
      consistent states);
    - player-facing texts and the look within the approved style, by its own recommended option (the engineer,
      2026-10-22: "do everything by the recommendations, I approve it all; I will look at the finished results and say
      what to change"): no draft waits for him; he reviews the finished screens and pages.
    Every look or text decision the agent takes alone goes into `docs/ui-decisions.md` marked "(agent)", so the
    engineer can veto it later.
  - **The agent stops and asks about:**
    - the style's character (new colours, fonts);
    - money, subscriptions and downloads;
    - decisions that affect the whole game or a large scope;
    - changes to these rules.
- **The game's code is not edited from here.** What the game needs becomes an issue in prime-game (with its `area:` label)
  and a note on #150.
- **Research claims carry a link**; anything not confirmed by a primary source says "(unconfirmed)".
- **Moving state** (who does what, what is next) lives only in GitHub issues, never in Markdown files.

## Layout
- `docs/ui-decisions.md`: the UI decisions made so far and where each was recorded. Read it before any screen work.
- `docs/research/<date>-<topic>/`: research reports.
- `pages/<page>/`: sources of the review pages; `pages/components/` is the generated component showcase.
- `tokens/`: the DTCG 2025.10 tokens of the chosen style, the single source of truth (`tokens/README.md`). `dist/` is
  generated from them (the pages' CSS, the game's pack, the contrast results) and never edited by hand.
- `tools/check.js`: runs every check (the token build, the Godot-safe lint, the contrast gates, the page builds); run it
  before every commit, CI runs it too. `tools/tokens/`, `tools/lint/`, `tools/contrast/`, `tools/visual/` (the local
  zero-change probe), `tools/a11y/`, `tools/manager/` (the manager's context command, #21): node 20, no packages.

## The process
References, then wireframes of every screen, then three style directions, the choice, tokens and components, the styled
screens, and finally handoff issues in prime-game.

## Codex handoff

Run `node tools/check.js` from this repo before delivery. The current style and preserved variation names are
explained in `tokens/README.md`. Keep copy in the copy deck. The game consumes the tagged pack and strings
independently through `ui-sync` and `ui-copy`. Check both lock files in the game before assuming it has a change.
Open any rendered evidence from its private preview or absolute local path before handing it to the director.
Report the task checkout, exact PR head and CI state using the game workflow.
