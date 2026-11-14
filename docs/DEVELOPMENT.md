# Development guide

How FoveaFocus is built and organised.

## Build Commands

```bash
# Development with watch mode
npm run dev

# Production build (runs TypeScript check + esbuild)
npm run build

# Build straight into the vault's plugin folder, with styles.css and manifest.json (its path is
# the first line of .vault-plugin-dir, a file git ignores, or the variable FOVEAFOCUS_PLUGIN_DIR)
npm run build:vault
npm run dev:vault
```

## Architecture Overview

FoveaFocus is an Obsidian plugin for RSVP (Rapid Serial Visual Presentation) speed reading of Markdown notes and PDFs. Class names carry the `FoveaFocus` prefix; CSS classes and CSS variables carry `foveafocus-` and `--foveafocus-`.

### Plugin Structure

**Core**

- **main.ts** - Plugin entry point: commands, ribbon icon, context menu, and the PDF command flows
- **src/rsvp-view.ts** - The reader, a `Modal`: UI, user interaction, loading of text
- **src/rsvp-engine.ts** - Reading engine: tokenisation (`tokenSpans`), timing, word iteration, headings, virtual timeline
- **src/markdown-parser.ts** - Markdown to the text that is read, with a map from every token back to its place in the note
- **src/latex-to-text.ts** - Inline LaTeX to Unicode text
- **src/filters.ts** - Section skip lists, heading matching, and the mapping from settings to filter options
- **src/pdf-view-integration.ts** - Bridge to Obsidian's PDF view: active PDF, remembered selection, cache of parsed PDFs
- **src/pdf/** - The PDF pipeline (see below); pure TypeScript with no Obsidian imports
- **src/settings.ts** - Settings tab: the speed and a live example at its head, the settings in groups under it, and the default to go back to (see "Settings Architecture")
- **src/settings-example.ts** - The live example of the settings tab: the reader's own word area and engine on a few words
- **src/types.ts** - Settings interface and defaults

**Support modules**

- **src/constants.ts** - CSS classes, timing values, limits
- **src/hotkey-handler.ts** - Keyboard handling inside the reader
- **src/word-display.ts** - Word rendering with heading/callout support. Fits the focus band to the font and its size, and every word into the band (see "The focus band")
- **src/dom-registry.ts** - DOM element registry
- **src/view-state.ts** - Reactive state with change tracking
- **src/outline-manager.ts** - The outline at the top of the reader: the path of headings the word stands under and the menu of all headings.
- **src/menu-builder.ts** - Dropdown menus for navigation. In the outline an item is indented by how deeply it is nested, and a callout carries the icon of its type
- **src/callout-icon.ts** - The icon and colour that the app's styles give a type of callout, read off a hidden `.callout` element so that types from snippets and other plugins are covered. Drawn in the outline and, in the reader, beside the first word of a callout's title
- **src/auto-load-manager.ts** - Loads text from the active Markdown editor
- **src/ui-builders.ts** - Buttons, number controls, toggles
- **src/services/** - timeout-manager, settings-validator, settings-model (which settings a device keeps for itself, the sets of pauses, how two setups differ), micropause-service (Strategy pattern), font-family (the fonts of the system), font-setting (the font setting as CSS)

### The token stream

Everything the reader plays is one string. `tokenSpans()` in `rsvp-engine.ts` is the only tokeniser: a token is a run of non-space characters, and a run of line breaks is one `'\n'` token. A start position is always a **token index** into that stream.

Both sources produce their text together with a map from tokens back to where they came from, so a start position is found by position and never by searching for the word's text (the same word occurs many times in a document):

- **Markdown**: `parseMarkdown()` returns `{ text, tokenStart, tokenEnd }` with source offsets per token. `tokenAtOffset(parsed, cursorOffset)` gives the token the cursor is in, or the next one that is read.
- **PDF**: every line of the narrative keeps its PDF.js runs (`LineRun`: origin, baseline, and which line word each word of the run became) and `wordToken` per word. `locateAnchor()` maps a text-layer selection to a token.

Any change to how text is cut into words must keep `tokenizeForEngine(text)` identical to the tokens the parser or the pipeline counted.

### View-Engine Separation

The view (`rsvp-view.ts`) owns UI and events; the engine (`rsvp-engine.ts`) owns reading logic and timing.

- View to engine: `setText(text, undefined, startWordIndex)`, `play()`, `pause()`, `updateSettings()`
- Engine to view: `onWordChange` and `onComplete` callbacks
- `loadText(markdown, source)` parses Markdown and maps `source.cursorPosition` (a character offset in the note) to a token
- `loadPlainText(text, source)` takes ready text; `source.cursorPosition` is then a token index

### Structure markers

- Headings: `# Title` becomes `[H1]Title` on its own line; the engine extracts headings up to the next `'\n'`
- Callouts: `> [!type] Title` becomes `[CALLOUT:type]Title`, treated as a pseudo-heading
- The PDF pipeline emits the same `[Hn]` markers for the headings it finds
- The marker stands before the first word of a title, and the title runs to the end of its line. The engine tells the view which title a word is part of (`WordChunk.title`), so that every word of a heading or of a callout's title is shown as one (bold, at the size of its level); the icon of a callout stands before the first word alone. The view strips the marker for display, and the engine holds the first word of a title longer

### The focus band

The band is the pair of lines across the word area, with a tick on each at the focus mark. It belongs to the settings and not to the word: `fitBand()` in `word-display.ts` sizes it from the font family, the font size and the height of the window, and from nothing else, so it stands still from word to word. The numbers are in `FOCUS_BAND` in `constants.ts`.

- **Height**: the room between the ticks is the reach of the font's letters and figures above and below the baseline, plus a fifth of the font size above and below. A tick is a third of the font size long. Every measure is a part of the font size, so the band looks the same round small text as round large; none of them has a least value in pixels
- **Measuring**: the reach comes from `measureText()` on a canvas, at the weights the reader uses. A box round a line of text says nothing about it: the line box of a font is set by the ascent and descent the font declares, not by where its letters end
- **Centring**: a browser centres a line on that declared ascent and descent, which leaves the letters of most fonts under the middle. The text is raised by the difference (`--foveafocus-ink-rise`), so the letters stand in the middle of the band in every font
- **Window**: the band takes no more than two fifths of the height of the window. A font size that asks for more is brought down for every word alike (`textSize`). In a window too low for the reader even so, the band comes down further (see "A low window" below)
- **Headings and callouts**: shown at their step up from the text size (`HEADING_MULTIPLIERS`) as far as the letters stay clear of the ticks, and at the largest size that does beyond that (`sizeFor()`). Clear means three pixels (`FOCUS_BAND.spare`): a browser paints up to two pixels past what it measures
- **Single words**: a word that holds anything but plain letters and figures is measured, and made smaller where it would cross a line, or a tick at the letter the eye rests on (`sizeThatFits()`); a word too wide for the area is made smaller to fit, down to the smallest size in the settings. Nothing else changes the size of a word, so the size does not pulse while reading
- **The letter the eye rests on**: one place further into the word for every four characters it has (`getORPIndex()`), which keeps the letter a little under a third of the way in. Up to 17 characters this is the table of the Squirt reader; that table ends at the fifth letter, which leaves nearly all of a long word on one side of the mark, so the step carries on. It goes no further into the word than the mark stands into the area (the mark stands further towards the start where chunks are shown), so that what comes before the letter has its room
- **Long words and links**: a word too wide for the area is made smaller until it fits with its letter on the mark, down to the smallest size in the settings (`shrinkFocusWordToFit()`). A link (a word with `://` in it, or one that begins with `www.`) is not read letter by letter, so it keeps its size. A word that does not fit even so is given another letter to rest on (`keepStartInView()`): further into the word where its end runs out and there is room before its start, less far in where its start would be lost. It then starts inside the area, as much of it as can be is in view, and its end runs out into the fade. Where even its first letter leaves the start of a link out, with the icon of a callout before it, the link is made smaller after all, until its start is inside. Whatever the word, a letter of it stands on the mark
- **Long words in parts**: while the reading runs, the view hands the display the turn of the word (`Turn` in `word-display.ts`). A word that would be made smaller than half its size (`SMALLEST_WHOLE`), or that fits the area at no size, is then shown part by part (`showInParts()`), where it has a hyphen, a dash or a slash to be parted at (`PIECE`) and is neither a link nor several words. The pieces are put together into as few parts as fit the area at the size of the text, tried by drawing them; each part but the last ends in its sign, and a part that is one piece too long is made smaller as any long word is. The parts share what is left of the word's time by their length (`RSVPEngine.timesOfParts()`), none has less than a plain word has at the speed that is set, and the engine holds the word for as much longer as that takes. Where the reading has stopped when a part falls due, the whole word is drawn. A word that is shown again without a turn (paused, stepped to, drawn again after a change of size) is shown whole. `splitLongCompounds` switches the parts off
- **The line under the letter**: its thickness and its distance from the letter are those of 32 px text and above; under smaller text both shrink with the letter. The fit counts it in (`underlineAt()`): in a font whose letters hardly reach below the baseline the line ends lower than they do, and the clear room and the size of headings allow for that, so that the line stays clear of the tick
- **Text as text**: a word is three inline runs (before the letter the eye rests on, that letter, after it), cut where a reader sees characters (`Intl.Segmenter`), inside a span with `dir="auto"`. Marks stay on their letters, joined scripts stay joined, and a word in a script written from right to left is set that way. `setDirectionFrom()` settles once per text whether it is mainly in such a script; the focus mark and the fade for the words that follow then change sides
- **Fade**: the area fades out towards the side the words that follow lie on. The word the eye rests on stays clear of it: the fade begins no sooner than that word ends (`--foveafocus-word-end`)
- **Drawing again**: the band is fitted and the word drawn again when the font size changes, when a font finishes loading and when the window changes its size (`refresh()`)

The reader sets `--foveafocus-focus-band`, `--foveafocus-focus-tick` and `--foveafocus-ink-rise` on the word area; `styles.css` holds the values for the moment before that. Places on screen are taken with `getBoundingClientRect()`.

### The lines of text round the word

The two panels have a fixed height, a whole number of lines, which holds the word in its place while the text in them changes. `fitContextToWindow()` in `rsvp-view.ts` finds how many lines the window has room for: it lays the reader out as it stands while it reads, tries the panels at one height after another, and keeps the tallest at which nothing spills out of the display area and the bar at the foot is inside the frame of the window and inside the screen (`readerFitsWindow()`). The trials happen before the browser draws again, so none of them is seen. No more lines are shown than that, whatever the settings ask for, and none where not one fits.

- The room is found again when the reader opens, when a text is loaded, when reading starts, when the window changes its size, when a font finishes loading, and when the font size, the outline or the settings change
- The reader has one control for the lines: off, or the number of lines that stand above the word and below it (`changeContextLines()`, `contextLinesSaid()`). Off lies one step under a single line, so the control cannot say a number while no lines are shown. It shows what is shown and stops at what fits (`syncContextControls()`); the number in the settings is kept, and counts again in a taller window
- The settings keep the lines beyond the first (`contextLines`), so the number shown to the user, in the reader and in the settings tab, is one more than the number kept
- The plugin is told the room (`contextRoom` in `main.ts`), and the sliders in the settings tab stop at it for the device the reader has been open on

### A low window

The band has its share of the height of the window, but the rest of the reader (the outline, the progress line, the controls) needs its height whatever the window. Before the lines of text round the word are tried, `fitBandToWindow()` lays the reader out without them and measures by how much it is too tall for its window (`readerOverflow()`). If it is, the band is brought down by that much and held there (`lowerBand()` in `word-display.ts`), which makes the text smaller for every word alike, as far as the smallest font size. The hold is lifted and found again every time the room is found, so a window made taller gets its band back.

The message shown before reading starts is taller than the band at most sizes. Where the window has no room for all of it, `fitMessageToWindow()` cuts it down: first to what is to be read and where it is from, then to what is to be read (`foveafocus-brief` and `foveafocus-briefest` on the word area).

### The row of controls

On a window of 768 px or less the buttons stand in one row under the progress line. The row is as wide as the window gives it and no wider, and its buttons give way (`flex-shrink`) before any of them leaves the window; their icons stay whole.

### Markdown parsing

`parseMarkdown(source, options)` is a line-based state machine. Never read: front matter, comments (`%% %%`, `<!-- -->`), display maths (`$$`), diagram and query blocks (mermaid, dataview, tasks), block IDs (`^id`), footnote definitions, horizontal rules. Optional (settings): code blocks, tables, tag lines (`Tags: #a #b`), link-only lines (`Related: [[A]] [[B]]`), the reference section, sections on the note skip list, inline maths. Inline syntax is reduced to its text: emphasis, highlights, wikilinks (alias, else last path component), links, embeds, footnote references, HTML tags, inline code.

### PDF pipeline (`src/pdf/`)

Order of work, as called from `analysePages()` in `index.ts`:

1. **extract.ts** - `page.getTextContent({ includeMarkedContent: true, disableNormalization: true })`: the same runs the viewer's text layer is built from. Cleans strings, drops rotated runs and runs of no width (typesetter's markers; accents excepted). A glyph that arrives as a control character (a font that names its glyphs by number) is read as its sign where the font calls it by a known name of the Mathematical Pi fonts (`PI_GLYPHS` in `pi-glyphs.ts`; the names are in the font's `differences`, which PDF.js hands over only in a document opened with `fontExtraProperties`, so `parsePdf()` takes a function that opens such a document beside one that was not opened so, and each font is asked once). The text of all pages is fetched first, then the fonts are asked, then the runs are placed: a font that was asked is read by its names in every run of the document and at every code (`inSigns()`), a character counting as a glyph's code only where the font's own `toUnicode` gives that code nothing and gives the character to no other code. Where such a font names a glyph at a code whose character PDF.js leaves out of the text (white space, the soft hyphen), `signsLeftOut()` follows the operator list of every page, keeping the state of the text as `canvas.js` keeps it (matrices, moves, spacing, kept states, forms), and puts each such glyph back as a run of its own. Any other glyph without a character is kept, moved to U+F800 plus its number; a blank at the start of a run takes none of the run's room
2. **glyphs.ts** - Characters at private code points: ligatures worked out per font from the words they occur in, Symbol-face Greek looked up, a lone pictorial character taken for a bullet. Glyphs kept from control characters are named per font where their places allow one sign only (degree, micro, multiplication, minus, plus-minus, list bullet) and are otherwise shown as U+FFFD. Before that, `nameFormulaSigns()` names the signs of a formula font laid out on the keys of a text font (the quarter, thorn and eth for equals, plus and brackets), and those that a companion font keeps on the keys 4, 5, o and m. Changes characters only, never the word count of a run
3. **analyse.ts / layout.ts** - Stamps repeated at one spot, words printed over a line of text (`overprints()`), line numbers (any column of bare numbers counting up at the pace of the lines), body size and fonts (the size of the long paragraphs; the layout runs a second time where that differs from the size with the most characters), margin bands (strips, sparse small-print notes, per page parity), column gutters by whitespace rivers (leader dots joined into rules; hinted short gutters need clearance on lines with text on both sides; `sideOverflow()` sets apart the end of a side column that ran over from the page before), lines (small capitals measured by their capitals; an accent printed apart from its letter is put on the letter it stands over, and the word is not cut at it; a blank with no room on the line is not a space; a radical or a sum from a font of large signs is put in the line it is printed in), blocks (never across lines further apart than double spacing; a bare page number is cut from the text under it; `splitByIndent()` tells items, first-line indents and hung notes apart; `lineStep()` gives the line spacing of a region that has no common one), headings hung in the margin moved in front of their paragraphs
4. **classify.ts** - Block kinds by shape (title, heading, paragraph, list, caption, table, equation, fragment; keys of abbreviations and small-print labels are fragments); contents entries; `reclaimText()` (list items, sentence ends, lines at the head of a column that carry a sentence on, and the words of a sentence set out in steps); page furniture by repetition; legends gathered (`joinCaptionParts()`: columns, panels, a label alone over its title, text under the title in another strip of the page, a legend cut in mid-sentence or continued over the page; a label with no text is dropped); side notes; stacks of labels and rows of column heads; `orderBands()` (two texts one over the other, each in two columns: the upper part of the next column is moved up behind the text it carries on); float contents around captions (`dropFloatContents()` returns what each table's caption took); `dropTableNotes()` (notes, keys, rows and cells of sentences beside the pieces of a table, a column of such cells); footnotes
5. **sections.ts** - Cover sheet in front, tail of the previous article, narrative start (abstract label, labelled parts, first paragraph), title, heading levels, reference list (by heading, by run of entries, then through its small print), start of the next article and a sheet added behind, skip-list sections, unheaded closing statements (also after a label of their own)
6. **narrative.ts** - Paragraphs, and list items that plainly run on, rejoined across columns and pages, captions, boxes of text and panels under headings of their own deferred past a hanging sentence, the cut part of a legend joined to it, words de-hyphenated; every word mapped to its token. `withBlock()` in `index.ts` builds the narrative again with one left-out block put back, for a start inside it
7. **locate.ts** - `locateAnchor()` (text-layer run, exact; a span of a run that was taken out of the page, kept in `PdfNarrative.removed`, starts nothing) and `locateWord()` (geometry, fallback)
8. **selection.ts** - Reads a DOM selection or caret off the text layer; DOM only, no Obsidian. A caret counts only in the run the pointer went down on (a click on an empty part of the page leaves a caret elsewhere)

Rules that matter when changing it:

- Layout decisions come from geometry and typography. Section names are matched only against whole headings or bold run-in labels (`headingMatches()`), never against body text. The few other places where words are read are listed in principle 2 of the specification; a new one belongs there too
- Anything that rewrites the text of a run (`glyphs.ts`) must keep its words: start positions are found by counting words in text-layer spans
- A run must stay a run: merging runs at extraction makes the words of the absorbed runs unreachable from the viewer
- The reference list is skipped as a section; text after it is still read unless `stopAtReferences` is set
- Font ids differ between subsets of one typeface; use `bodyFonts` / `Block.plain`, not id equality, to ask "is this body type"
- When unsure whether a block is prose, it is dropped (false exclusion over false inclusion)
- "Does this line end a sentence" is asked through `sentenceEnds()` in `layout.ts` everywhere, so that note marks after a full stop and abbreviations are judged one way
- `bodySize` can be the size of the methods where a paper sets them smaller and at length; a rule that asks "is this small print" should compare with the text around the block where it can

The behaviour is specified in `docs/pdf_rsvp_behaviour_specification.md`.

### Obsidian Integration Points

- **Reader**: a `Modal` (`FoveaFocusModal`), opened by `openModal()` in main.ts
- **PDF document**: taken from the open viewer (`view.viewer.child.pdfViewer.pdfViewer.pdfDocument`, not public API) when available, else loaded with `loadPdfJs()` from the file's bytes.
- **PDF selection**: `selectionchange` and `pointerdown` on each window's document; the last selection in a PDF text layer is remembered for 20 s because the command palette takes the selection away
- **Parsed PDFs**: cached per file (mtime, size, filter options), three at most

### Hotkey System

Inside the reader, `handleKeyPress()` in `rsvp-view.ts` takes some keys for itself: Ctrl or Cmd with Left or Right (the start, the end), Up and Down alone (the previous and the next heading) and S (the reader's panel). Every other key goes to `HotkeyHandler`, whose keys come from settings (`hotkeyPlay` default `Space`, `hotkeyRewind`, `hotkeyForward`, `hotkeyIncrementWpm`, `hotkeyDecrementWpm`, `hotkeyQuit`). The keys for the speed are Up and Down, which alone are taken for the headings, so they change the speed with Shift held. The Shortcuts group of the settings tab lists the keys as they act (`showKeys()` in `settings.ts`): a key that is changed in either place has to be changed there too. The reader is a modal, so `Space` does not interfere with typing in notes.

### Settings Architecture

Settings are defined in `src/types.ts` (`FoveaFocusSettings`, `DEFAULT_SETTINGS`), validated in `src/services/settings-validator.ts`, and edited in `src/settings.ts`. A new setting needs all three, and a name in `NAMES` in `src/settings.ts`. Filter settings are turned into parser and pipeline options by `markdownFilters()` and `pdfFilters()` in `src/filters.ts`.

The settings tab (`src/settings.ts`):

- **Head**: the speed, and under it the live example (`SettingsExample`): a `WordDisplay` and an `RSVPEngine` on a heading and two short paragraphs, so that a change shows as it does in the reader. Under the word area stands every word with a bar for how long it is held (`RSVPEngine.getWordDurationsMs()`). After a change that the example has something to show of, it is played once; it never plays on its own. A setting can have the example mark the words it bears on: those that are held for another length of time when the setting is another (`mark()`). A text too large for the example is shown smaller in it, as the reader shows it in a low window, and a line says so
- **Rows**: the tab draws its own rows (`row()`: a name and what is said of it on one side, the controls on the other, a thin line between two rows), not the rows of the app's settings, so that the settings stand as one plain list whatever a theme makes of the app's rows, with what a slider is set to said once, by the row. The controls are the app's: its switch (`ToggleComponent`) and its slider (`SliderComponent`), which draws itself as the app does in the version at hand, the filled part of its track included; buttons and fields by their plain elements. A plain `input` of the type `range` is not the app's slider: newer versions of the app fill the track as far as the handle from their own code, and a plain one stays filled at its start alone. The app's slider also shows its number beside itself from 1.13 on; the row has it show nothing there (`setDisplayFormat()`, where the app has it) and shows the number itself, in a field that looks like one and can be typed over (`addNumber()`). What is typed is set to the nearest step. The field and what is said beside it keep the room of the longest they come to, so that the slider keeps its length while it is dragged
- **One table of limits**: `LIMITS` in `constants.ts` holds the range of every number. The settings tab, the reader's panel, the engine and the validator all go by it, and the validator holds a pause to the strongest the tab offers (`PAUSES` in `settings-model.ts`). What the tab can show is what the reader can set and what a file of settings may hold
- **Room for the reader's panel**: the panel stands over the bar at the foot of the reader and under the two buttons at its top. Where the reader is lower than that asks for, as in the app's window on a phone with no lines round the word, `makeRoomForPanel()` in `rsvp-view.ts` makes the reader taller while the panel is open, as far as the window has room (`readerOverflow()`); the rows of the panel do not shrink, so in a window without the room the panel is moved through. The height holds for as long as the panel is open, so the reader does not close in on the panel where lines are taken away there. `fitContextToWindow()` measures the reader without it and has it set anew, so a window that gets lower under the open panel is fitted as with the panel shut
- **In step with the reader**: the reader's panel shows some of the same settings, under the same names. Its speed and text size stand in fields and can be typed over (`createNumberControl()` with `onTyped`, `typeValue()` in `rsvp-view.ts`), set to the nearest step as the tab sets them. A change made in the tab while the reader is open is taken in by the reader and shown in its panel (`updateSettings()`, `syncPanel()` in `rsvp-view.ts`); a change made in the reader is drawn by the tab where it is on show (`refresh()`, called from `main.ts`). A setting that is added to one of the two places has to be looked for in the other
- **A window of their own**: the app may show its settings in a window apart from the main one. What the tab adds to the page belongs to the window the tab stands in, not to the main one: the font suggestions (`FontFamilySuggest`), the example's observer, and the frames in which a word is put on its mark (`WordDisplay`)
- **Groups**: Reading, Pauses, Look, What is read, Starting, Shortcuts; one is on show at a time. A number is set with a slider or typed, and the example follows the slider while it is dragged; the file of settings is written once the changing has stopped (`SAVE_AFTER`) and when the tab is left
- **This device**: speed, text size, words at once, the lines round the word, the outline, the slow start and the switch of the pauses are kept twice, for the computer and for the phone (`DEVICE_PAIRS` in `settings-model.ts`). The tab shows and sets those of the device it is open on, which it tells as the reader does (`Platform.isMobileApp`), and such a setting says beside its name which device it is kept for (`keptPerDevice()`): a small icon of the device, which takes less room than words, with the words told on pointing at it
- **Pauses**: one choice (off, light, standard, strong) sets all nine strengths (`choosePauses()`); the standard set is the defaults, the others keep a half and one and a half times what each pause adds. Off leaves the strengths as they are, and strengths that are those of no set are offered as the user's own. A strength is kept as how many times as long as a plain word its word is shown. The tab sets it as what the pause adds: the slider counts in words (the strength less one), the field is typed in milliseconds at the speed that is set (`typedAs` in `addNumber()`), and the two follow the speed. The row for two pauses on one word says what adding and multiplying come to, in the same milliseconds, on the last word of a paragraph
- **What is read**: every switch reads when it is on, whichever way its setting is kept (`skipTables` is shown as "Read tables", reversed)
- **Colours**: empty means the colour of the theme. Nothing is set at first run; a setup that holds exactly the three colours the plugin used to start with is taken as holding none (`validateSettings()`)
- **Your default**: a setup kept beside the settings in `data.json` under `savedDefault` and held by the plugin. A computer and a phone each save a default of their own into it: saving sets in it what the device shows (`setShown()`, `shownOn()` in `settings-model.ts`: the device's own settings and those both devices share) and marks the device in `savedDefaultOn`. The settings both devices share so have one default, which the device that saved last has set; what a device keeps for itself has the default that device saved. Restoring, and going back to the settings the plugin starts with, likewise set only what the device shows, and either can be undone until the next change is saved as a default. A default that was saved before each device had its own stands for both. The line under the row names the settings, among those the device shows, in which the setup differs from the saved one (`differing()`)

### Micropause System

Micropauses lengthen the base delay (`60/WPM * 1000 ms`). A multiplier is how many times as long a word is held where that pause alone falls on it. Where several fall on one word, what each adds is added up: the last word of a paragraph that also ends a sentence is held 1 + 1.5 + 1.5 = 4 times as long. A pause so adds the same time wherever it falls. With `pauseStacking` set to `multiply` the multipliers are multiplied instead (6.25 times). All multipliers are configurable in settings:

- `micropausePunctuation` (2.5x): the end of a sentence: `.`, `!`, `?` or an ellipsis, also inside closing quotation marks or brackets
- `micropauseOtherPunctuation` (1.5x): `;`, `:` or `,`, also inside closing quotation marks or brackets
- `micropauseNumbers` (1.8x): words containing digits
- `micropauseLongWords` (1.4x): words of 9 to 12 letters, and as much again for every four letters more (13 to 16: 1.8x, 17 to 20: 2.2x), up to 40. Figures count as letters, the signs on a word do not. A link is held as a word of 9 to 12 letters is, and so is every long word with `micropauseLongWordsGrow` off
- `micropauseParagraph` (2.5x): paragraph breaks (`'\n'` tokens)
- `micropauseSectionMarkers` (2.0x): what counts off sections or items (`1.`, `2.1`, `IV.`, `a)`, `(3)`), first on its line
- `micropauseListBullets` (1.8x): a bullet on its own (`-`, `*`, `+`, `•`), first on its line
- `micropauseCallouts` (2.0x): callouts
- `micropauseHeadings` (2.0x): the first word of a first-level heading. A lower heading adds a share of what that adds (H2 0.8, H3 0.5, H4 0.3, H5 0.2, H6 0.1): 1.8x, 1.5x, 1.3x, 1.2x and 1.1x as the plugin starts

A pause goes by the word as it is read, and by what stands round it; the engine hands the pauses the word, the word that follows it on its line, and whether it is the first of its line (`pauseAt()`).

- The marker of a heading or callout is not part of the word: its figure does not make the word a number, nor its length a long word
- A full stop ends a sentence at the end of a line, or where the next sentence begins. A small letter or a figure after it goes on with the sentence the stop stands in (`e.g. in`, `Fig. 2`, `et al. (2020)`), and before a capital a run of initials, a title or other shorthand does not end one either (`U.S. Senate`, `Dr. Lee`). A single letter with a stop is taken for the end of a sentence
- A stop inside a number does not make it a section number (`0.05`, `1.5-fold`), and what does count off a section is neither the end of a sentence nor a number to be read
- A word that only begins with `-`, `+` or `*` is not a bullet (`-5`, `+1`)

Time estimates use the same model as playback (the engine's virtual timeline), including slow start and acceleration.

## Testing in Obsidian

```bash
npm run build:vault
# then reload Obsidian (Ctrl+R / Cmd+R)
```

The vault build writes `main.js`, `styles.css` and `manifest.json` into the plugin folder. `npm run dev:vault` does the same on every change.

## Code Conventions

- **Console logging**: Errors only, prefixed with `FoveaFocus:`
- **Token index vs position**: Positions handed to the engine are token indices; character offsets and page coordinates are converted by the parser's map or by `locateAnchor()`
- **Event throttling**: Cursor tracking uses 150ms throttle to balance responsiveness and performance
- **Non-ASCII in sources**: New files are ASCII; other characters are written as `\uXXXX` escapes, except in tables marked `unicode-table`
- **Styling**: Use CSS variables for theme compatibility (`var(--text-muted)`, etc.)
- **Icons**: No emoji anywhere: not in the interface, not in messages, not in the documents. Icons are the app's own, drawn with `setIcon()`; the icon of a callout comes from `src/callout-icon.ts`

## Obsidian plugin guidelines

The plugin follows the guidelines at https://docs.obsidian.md/Plugins/Releasing/Plugin+guidelines, which a plugin has to meet to pass review. The ones that have mattered here:

### Security

No `innerHTML` or `outerHTML` with text that comes from a note: a note can hold a `<script>` tag, and it would run. Text goes in through `textContent` or the DOM helpers (`createEl()`, `createDiv()`, `createSpan()`).

### Resource management

`onunload()` does not call `detachLeavesOfType()`. Detaching stops Obsidian from restoring the positions of the leaves when the plugin is updated; left alone, they are set up again where they were.

### Styling

Styles live in `styles.css` as classes built on the theme's CSS variables (`var(--text-muted)`, `var(--text-error)`), not as inline styles on elements:

```typescript
el.addClass('warning-text');
// styles.css: .warning-text { color: var(--text-error); }
```

### Logging

The console stays clean: no debug output in a release, errors only (`console.error()`).

### DOM

Elements are made with Obsidian's helpers (`containerEl.createEl()`, `createDiv()`, `createSpan()`) and cleared with `el.empty()`.

### UI text

Sentence case ("Template folder location", not "Template Folder Location"). Section titles in the settings use `setHeading()`:

```typescript
new Setting(containerEl).setName('Section name').setHeading();
```

### App instance

`this.app`, never the global `window.app`, which is there for debugging only.

### TypeScript

`const` and `let`, not `var`; `async`/`await` rather than chains of `.then()`.
