# Tufte for Obsidian

![Obsidian Theme](https://img.shields.io/badge/Obsidian-Theme-7B2FBF) ![license MIT](https://img.shields.io/badge/license-MIT-4C9A2A) ![Dark & Light Supported](https://img.shields.io/badge/Dark_%26_Light-Supported-C9A227) ![Mobile Supported](https://img.shields.io/badge/Mobile-Supported-1E88C7)

**English** | [简体中文](README.zh.md)

An [Obsidian](https://obsidian.md) theme adapted from [Tufte CSS](https://edwardtufte.github.io/tufte-css/), carrying Edward Tufte's book design — ET Book type, marginalia, restrained rules, one deliberate red — into every corner of the app, with a full Chinese typographic system (宋体正文、楷体示例、黑体数据) alongside the Latin one.

**Please visit the documentation for a full description: [Documentation](https://dclin.me/TufteObsidian/)**

![Tufte for Obsidian — the Bases bookshelf gallery, light and dark.](screenshot.png)

## What the theme covers

- **Typography** — ET Book (embedded, offline; MIT-licensed) with Palatino/Georgia fallbacks; Gill Sans for data, chrome, and (since 1.17.0) the whole interface; a reading measure of at most 55rem with a marginalia gutter a third as wide, on the same left edge in Live Preview and Reading view; lining tabular figures wherever digits stack. **Every face and weight is a knob**: serif, sans and the Chinese companions — Source Han presets, the bundled Cabin, or any installed font — are chosen from Tufte Suite's Typefaces settings.
- **Tables and Bases** — prose tables and Obsidian's Bases database views share one specimen-table register modeled on *Beautiful Evidence*: a single hairline under the head, no vertical rules, alignment does the work. If you prefer a frame, the **Table borders** switch in Tufte Suite's settings (off by default) sets Markdown tables after a railway timetable in one of Tufte's books: a beige band behind the headings and the first column, and thin ochre lines around the table and between its rows. The Bases **cards view renders as a bookshelf gallery** — frameless covers on a shelf line with centered title-page captions.
- **Banners** — a CSS-native `[!banner]` callout that opens a note with a plate across the text column and the gutter, the way Tufte's chapters open.
- **Quiet chrome** — sidebars, tabs, menus, and the graph in paper-and-ink; glass chrome at 95% opacity with a frost, including a whole-window translucent mode (three Style Settings sliders).
- **Chinese typography** — 宋体 body, 楷体 for italic contexts (epigraphs, captions, attributions), 黑体 for data labels, punctuation squeeze at wraps, and CJK-aware fallbacks for Windows.
- **Tags, highlights, callouts** — colored text instead of pills; a six-hue accessory palette held below the accent's chroma so red keeps its pointer meaning.

Light and dark modes throughout; WCAG AA contrast documented in the stylesheet.


### Sidenote Function as Edward Tufte's Handout Design
One of the core features of Tufte's handout and book design is the sidenote, which can be traced back to the [Marginalia](https://en.wikipedia.org/wiki/Marginalia) commentary. I found this feature helpful for my note-taking process—once I started to use it, I gradually found many places to insert a sidenote where I didn't notice before.

<img width="809" height="167" alt="Sidenote-1" src="https://github.com/user-attachments/assets/fc615a85-6823-48c3-a30b-ed5bbc84c1d0" />
<img width="813" height="218" alt="Sidenote-2" src="https://github.com/user-attachments/assets/2feea790-b8b5-477a-936e-c3d05449cc8e" />

### Backlink Renderer
Backlinks are a core feature of the [Zettelkasten](https://en.wikipedia.org/wiki/Zettelkasten) (or slipbox) note-taking method. I made a plugin so that it renders the Markdown format instead of displaying the source code directly.

<img width="819" height="289" alt="BacklinkRender" src="https://github.com/user-attachments/assets/b8335034-de97-4816-85d8-5b86c93ec1aa" />

### Enhancing Figure Function 
The theme supports three modes of figure display, including displaying figures on the sidenote area.

<img width="812" height="518" alt="FigureMode-1" src="https://github.com/user-attachments/assets/4b41b036-0d3e-470e-97db-90364d71e714" />
<img width="860" height="607" alt="FigureMode-2" src="https://github.com/user-attachments/assets/24bbcb28-e240-4b35-bfa9-1bd83b463d72" />
<img width="833" height="606" alt="FigureMode-3" src="https://github.com/user-attachments/assets/c521476d-d62f-46f1-a280-8271e50662bb" />

If you drag the image into the pane, a modal will pop up and ask you for more details of that figure, including captions, numbers, and names. It also supports multiple image displays and [image quilts](http://imagequilts.com/).

<img width="545" height="707" alt="FigureSetting" src="https://github.com/user-attachments/assets/a9f18cc3-0c6a-4b59-8c57-26cbbe8516d9" />
<img width="851" height="453" alt="ImageQuilt" src="https://github.com/user-attachments/assets/08cc4703-e9dc-4003-9ed2-6746cab96853" />

## The companion plugin — Tufte Suite

The theme stands alone, but one plugin completes the Tufte writing system: **[Tufte Suite](https://github.com/PleiadesM/tufte-suite)**. It carries eight modules, each switchable on its own in Settings → Tufte Suite:

| Module | What it does |
|---|---|
| **Tufte Sidenotes** | Renders `[^…]` footnotes and `[!sidenote]`/`[!marginnote]` callouts as true sidenotes in the margin gutter (Reading view), keeping the editor single-column. |
| **Tufte Figures** | Drop or paste an image to compose column, full-width, and margin figures with proper captions; multi-image rows; an image-quilt generator; auto-numbered references. |
| **Tufte Inline** | Inline shorthands: `^^text^^` small-caps openers, `&&text&&` italic run-ins, `@@字@@` two-line CJK drop caps. |
| **Tufte Backlinks** | Renders Linked/Unlinked mention snippets as formatted Markdown — headings at body size, the backlink reference itself bold, underlined and accent red. |
| **Roam Research Sidebar Mode** | Off by default. A main panel and one sidebar panel after Roam Research, with stacked tabs as flat bars. |
| **Explorer Pins and Icons** | Pin files and folders to the top of their folder in the file explorer, and give any item an icon and a color. |
| **Progress Property** | A Progress property type: a number from 0 to 100 drawn as a bar, with a dot at each milestone, set by dragging in the Properties panel and in Bases tables. |
| **Note Banner** | Draws the image named in a note's `banner` property as a band across the top of the note, fading into the page, in Live Preview and Reading view. |

> **The first four used to be four separate plugins, and are now archived.**
> They shipped individually until August 2026 (Tufte Sidenotes 1.7.0, Tufte Figures 1.7.2, Tufte Inline 1.2.0, Tufte Backlinks 1.0.1); four installs, four update prompts, four sets of settings for what is one writing system. Tufte Suite 1.0.0 supersedes all four, and **all future plugin work happens there** — the standalone repositories and the frozen copies in [`plugins/`](plugins) receive no further updates. The other four modules were written for the Suite and were never separate plugins.
>
> Nothing is lost in the move: the Suite embeds each plugin's code byte-for-byte as a module, so behavior is unchanged, and turning a module off leaves you exactly where the standalone plugin was uninstalled. **If you already run the four, disable them before enabling the Suite** — otherwise everything renders twice. The Suite imports their settings and image-quilt store on first load, and keeps the old command ids so bound hotkeys keep working.

## Install

Both halves are in Obsidian's community directories — nothing to download by hand:

- **Theme:** Settings → Appearance → Themes → *Manage* → search **Tufte** → Install and use. (Or open `obsidian://show-theme?name=Tufte`.)
- **Plugin:** Settings → Community plugins → *Browse* → search **Tufte Suite** → Install → Enable. (Or `obsidian://show-plugin?id=tufte-suite`.)

Manual install still works: put `theme.css` and `manifest.json` from the [latest release](../../releases/latest) in `YourVault/.obsidian/themes/Tufte/`; put `main.js`, `manifest.json`, and `styles.css` from the [Tufte Suite release](https://github.com/PleiadesM/tufte-suite/releases/latest) in `YourVault/.obsidian/plugins/tufte-suite/`, then enable it under Community plugins.

Optional: install the community **Style Settings** plugin to get sliders for the glass chrome (opacity, blur, translucent-window sheet). Typeface choices and the **Table borders** switch live in **Tufte Suite's own settings**, not in Style Settings.

## Requirements

- Obsidian 1.4.0 or newer (Bases styling targets 1.9+).
- No fonts to install and no network access needed — ET Book and Cabin are embedded in the stylesheet.

## Credits

- [Tufte CSS](https://github.com/edwardtufte/tufte-css) by Dave Liepmann and contributors — the typographic source this theme adapts.
- [ET Book](https://github.com/edwardtufte/et-book) © Dmitry Krasny, Bonnie Scranton, Edward Tufte, Adam Schwartz — MIT license, embedded in `theme.css`.
- [Cabin](https://github.com/impallari/Cabin) © the Cabin Project Authors — SIL OFL 1.1, embedded in `theme.css` as the bundled sans of the typeface settings.
- [Simple Banner](https://github.com/eatcodeplay/obsidian-simple-banner) © Sandro Ducceschi — MIT license, the plugin that Tufte Suite's Note Banner module is based on.
- Edward Tufte's books — *The Visual Display of Quantitative Information*, *Envisioning Information*, *Visual Explanations*, *Beautiful Evidence* — the design authority behind every decision here.

## License

[MIT](LICENSE) © 2026 Daocheng Lin. The embedded ET Book (MIT) and Cabin (SIL OFL 1.1) fonts remain under their own licenses and copyrights.

## Changelog

- **1.26.1** (2027-01-01)
  - Table cells no longer shift while you edit them
  - Column headings stay bold while you edit them
  - Pair with Tufte Suite 1.6.3
- **1.26.0** (2026-12-30)
  - Live Preview and Reading view start on the same left edge
  - Margins after Tufte CSS, on a page at most 1400px wide
  - Reading view page 1.25 times the Live Preview column
  - Titles, banners and full-width figures span text and notes
  - Narrow panes: one 84% column in both modes
  - Same spacing around headings in both modes
  - More space above headings than below
  - Tighter lists in Reading view
  - The red period after a property tag no longer wraps
  - Add table borders, switched on in Tufte Suite's settings
  - Pair with Tufte Suite 1.6.0
- **1.25.0** (2026-11-29)
  - Callouts, code blocks and quotations at most 75% wide
  - Their text shares the quotation's indent
  - More air on the right of callouts and code
  - Code language label moved to the corner
- **1.24.1** (2026-11-29)
  - Looser rows in the Properties panel
  - Callouts start at the text edge, no indent
  - Code blocks likewise in Reading view
- **1.24.0** (2026-11-28)
  - Bases tables: list values as plain words, no commas
  - A list item's remove button appears on hover
  - Bases table dates without the calendar icon
  - Tighter Bases table rows, sized from the text
  - Pair with Tufte Suite 1.5.0
- **1.23.0** (2026-11-28)
  - Light mode: the whole frame takes the page's paper
  - Folder names in full ink in the file explorer
  - Properties as a card: closer rows, fitted key column
  - Property tags and lists end in a red period
  - Property dates without the calendar and link icons
  - Checked boxes keep their border, with a red tick
  - Finished tasks in light grey, not struck through
  - No hover frame around callouts in the editor
  - Hover previews show the note's title
  - Pair with Tufte Suite 1.4.0
- **1.22.0** (2026-11-03)
  - Callouts take the code block's ground and width
  - Code blocks and callouts on a dark grey in dark mode
  - Smaller note names in hover previews
  - Embedded Bases lists no longer collapse after scrolling
  - Pair with Tufte Suite 1.3.1
- **1.21.0** (2026-09-18)
  - Bold Chinese takes Songti's Black cut
  - Bold English a hairline heavier
  - Cream labels on the red buttons in dark mode
  - Tables centered in the text column
- **1.20.0** (2026-09-17)
  - Code blocks take css4.pub's beige ground on light paper
  - Syntax colors in Gruvbox, light and dark
  - Code in the platform's monospace, at css4.pub's spacing
  - Editor gutter numerals in the code face
  - No spell-check underlines inside code
- **1.19.0** (2026-08-29)
  - Now, the Style Settings panel speaks 23 languages
  - Pair with Tufte Suite 1.3.0
- **1.18.0** (2026-08-14)
  - Adjust the Properties panel
  - Now, the Style Settings panel speaks Chinese
  - Pair with Tufte Suite 1.2.0
- **1.17.0** (2026-08-14)
  - Make typefaces adjustable: Latin and Chinese faces and weights (Tufte Suite → Typefaces)
  - Bold follows the body weight
  - Set the interface in Gill Sans, one size larger
  - Embed Cabin as the bundled sans
  - Pair with Tufte Suite 1.1.0
- **1.16.3** (2026-08-14)
  - Limit the reading layout to note panes
  - Update the print geometry for figure captions
- **1.16.2** (2026-08-11)
  - Enlarge the lead-in slightly
  - Tighten the space after H1
- **1.16.1** (2026-08-11)
  - Inline shorthands now survive nested markup
- **1.16.0** (2026-08-04)
  - Add print / PDF export in the Tufte style
  - Reset tables on the booktabs model
  - Tint highlights; tone down unresolved links
- Earlier releases — see [Releases](https://github.com/PleiadesM/TufteObsidian/releases).
