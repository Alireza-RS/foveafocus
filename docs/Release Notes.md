## 1.0.0 (14 November 2026): PDF reading rebuilt, note filtering, exact start positions

### Added

* PDF reading for journal articles, rebuilt on page layout: columns, headings, captions, footnotes, running headers and reference lists are recognised from the positions and typography of the text, and the article is read in reading order across columns and pages.
* Settings for what is read from notes (code blocks, tables, inline maths, tag lines, link-only lines, reference section, sections to skip) and from PDFs (title, captions, title-page details, footnotes, stop at the reference list, sections to skip).
* Inline LaTeX in notes is read as symbols.
* A settings tab built anew. At its head stand the speed and a live example: the reader's own word area on a few words, with a bar under every word for how long it is held. A change shows there at once, and the example is played once after it. The settings stand in groups (Reading, Pauses, Look, What is read, Starting, Shortcuts), in plain words; a pause is shown in milliseconds at the speed that is set, and the example marks the words a pause bears on. One choice (off, light, standard, strong) sets all the pauses. A computer and a phone are each shown their own settings.
* A default of the user's own: the setup can be saved, restored, and set back to the settings the plugin starts with. Going back can be undone. A computer and a phone each save their own: the buttons act for the device they are pressed on and leave alone what the other device keeps for itself.
* Long hyphenated words in parts. While reading, a word joined by hyphens, dashes or slashes that would have to be made smaller than half its size, or that fits the area at no size, is shown part by part: in as few parts as fit the area at the size of the text, each part but the last ending in its hyphen. The parts share the time of the word, and none is shown for less than a plain word is; the word is held longer where that takes it. Paused on any of its parts, the word is shown whole at once. A word that fits at half its size or more stays whole, and so does a link. It can be switched off in the settings.
* A button that closes the reader, beside the one for its settings.
* Settings for what was fixed: whether the pause for a long word grows with the word, whether the pauses on one word are added or multiplied, the pause at a heading, whether headings are shown larger, and the length from which a selection is read on its own.
* PDF reading on a wider range of layouts. Left out: notes and key terms in the side margins, glossary columns beside the text, line numbers in either margin or in the gutter, upright watermarks, running heads that change with the chapter, lists of contents, sheets added in front of or behind a download, the end of the previous article and the start of the next where a journal runs its articles on, reference lists that have no heading, and thanks, funding and interest statements printed without a heading. Kept: quotations set small at the foot of a page, list items made of names and numbers, the last words of a sentence that sit alone under their paragraph, justified lines of few words, lines that are mostly a term in smaller type.
* Ligatures and Symbol-face Greek that a file stores without names ("speci□c", "TGF□1") are spelt out.
* Accents that a file prints apart from their letters are read on the letter they stand over: a name is no longer cut in two at its accent or read with the accent on the wrong letter, and a hat or bar on a variable is no longer a word of its own.
* Signs from fonts that name their glyphs only by number are no longer dropped. The degree, the micro sign, the multiplication sign, the minus and the plus-minus are named where their place allows no other sign ("stored at −80 °C", "2.2 × 10⁻¹⁶", "200 μg/mL"); signs that cannot be told, such as a Greek letter or a sign of comparison, are shown as �.
* A blank that the file records where the line has no room for it is no longer read as a space: citation numbers and indices stay on their words ("disease [1,2].", "H₂O₂"), and compounds, addresses and web links are no longer cut after a hyphen, a dot or a stroke.
* Words printed over a line of text, such as a journal's credit hidden behind the first line of a figure legend, are left out.
* A list item cut at the foot of a column is joined to the rest of its sentence in the next column.
* Numbered subsection headings set smaller than the text, headings hung in the margin, and titles set no larger than the text are recognised. Abstracts printed in labelled parts, or behind a cover and a graphical abstract, are found.
* Tables are left out whole: their notes and keys, rows that arrive as one line, cells that hold whole sentences and columns of such cells are told from the pieces of the table beside them. A key of abbreviations under a figure is left out too, and so is a figure number printed with no legend. A table label on a line of its own is read with the title under it.
* Figure legends are read as one text: a legend in print only a little smaller than the text stays with its title, and one cut off at the foot of a column or page is joined to the part that carries it on.
* A sentence is no longer cut in two by a panel with a heading of its own ("Significance", "Impact statement"), by the last lines of a side column that run over to the next page, or by note marks after a full stop.
* More headings are recognised: in capitals and small capitals (ranked one level under capitals), smaller than the text, ending in a question mark, centred, or set in the style of the text on a line of their own.
* A footnote that opens with its mark is left out whatever stands above it. A copyright line under an abstract is left out without the last sentence of the abstract. Funding statements under the labels "Funding/Support" and "Role of the funder/sponsor" are skipped; a skip list saved earlier gains these labels when it is reset to the default in the settings.
* A sentence is no longer cut in two by a box of text set into a column ("Box 1"), by a panel of several parts under headings of their own, or where an abstract in two columns stands over the start of an article in two columns. A name in italics at the head of a column no longer starts a paragraph of its own.
* A paragraph is no longer cut at a number, a letter or a dash that happens to open a line, at a decimal that ends a sentence there, or before a last line in italics. Notes hung from their first lines are read note by note. A sentence set out in numbered steps with formulas between them is read in its own words, and no step is taken for a heading.
* Figure legends are gathered from more arrangements: the part for each panel, a second column in the print of the text, text that the lettering of the figure parts from its title in the order of the page, and a legend that goes on over the page. "Continued on next page" and "See next page for caption" are not read. A label inside a drawing in the print of the text, and the heads of the columns of a table, are left out.
* The signs of formula fonts that reach the reader as letters and figures are named: "n ¼ 10" is read "n = 10", "P50.05" and "Po0.05" are read "P<0.05", and "10 mg" set with the micro sign of such a font is read "10 μg". A radical or a sum is read in the line it is printed in. Lines of text with mathematics in them are no longer left out as rows of a table.
* An index under a letter ("H₂O₂") is no longer lost or left on a line of its own where the line also carries small raised marks; whole lines of statistics set that way are read again. A name with dots in it that is cut at the foot of a column is read in one piece.
* A page number at the head of a column is no longer read into the heading or the legend under it. A short paragraph in small print over a reference list in smaller print is read. A notice in a side column of a title page is left out.
* The signs and Greek letters that papers of the years around 2000 set in the Mathematical Pi fonts are read as what they are: "n = 12", "P < 0.05", "37 °C", "≥ 5", "TGF-β", "ΔCt". These fonts name their glyphs by catalogue numbers of their maker, which no PDF viewer understands, and every such sign used to be shown as �. 588 names are known, after the maker's own chart of the six fonts: the signs of arithmetic and of comparison with their crossed-out forms, the Greek alphabet in both cases, primes, dashes, brackets, the signs of sets and of logic, arrows and shapes.
* Signs that went missing without a trace are read. A PDF viewer takes the ninth to the thirteenth sign of such a font for white space and leaves it out of the text, so that "n = 12" could be read as "n 12". These signs are put back where they are printed.
* A sign that stands at the code of a letter or a digit is read as the sign, and no longer as that letter. A glyph of these fonts that has no character of its own (a rule, a piece of a large bracket, an accent) is shown as �, never as a letter.
* Letters in script, Fraktur and double-struck type are read as plain letters, and a slanted "less than or equal to" is read as ≤.

### Changed

* The start position in a note comes from a map between the note and the text that is read. The start position in a PDF comes from the text-layer run the selection starts in. Neither searches for the word, so a repeated word can no longer start the reader at its first occurrence.
* "Launch" in a PDF loads the whole article and starts at the selected or clicked word; rewinding before the start and heading navigation work. With nothing selected, or after a click on an empty part of the page, it starts at the beginning. With the selection in text that is normally left out (a table, a footnote, the reference list), reading starts on that word and goes on into the text that follows; a notice says what the word stands in.
* The outline of a note or PDF is indented by how deeply each heading is nested, not by its level: an H3 straight under an H1 is one step in. A callout is shown under the heading it sits in, with the icon and colour Obsidian gives its type, and no longer as a seventh heading level.
* Every word of a heading, and of a callout's title, is shown as a title: bold, at the size of its level. Only the first word used to be, and the rest of the title looked like the text under it.
* The pauses go by the word as it is read and by what stands round it. Before, the marker of a heading counted as part of its first word, so that its figure made the word a number and its length a long word; a full stop inside a number or an abbreviation was taken for a section number (`0.05`, `1.5-fold`, `e.g.`); an abbreviation was taken for the end of a sentence (`et al.`, `Fig.`, `Dr.`); a number that ended a sentence was held nine times as long as a word; a sentence that ended inside quotation marks or brackets got no pause; and a word that began with `-`, `+` or `*` was taken for a list bullet (`-5`).
* The lines of text round the word have one control in the reader: off, or the number of lines that stand above the word and below it. There used to be a tick box and a counter beside it, and the counter went on counting with the lines switched off. The number is the lines that are seen; it used to be one less. The settings tab shows the same number. Lines that are switched on in the reader show at once, also before the reading has started.
* The reader's own panel calls its settings what the settings tab calls them: speed, text size, words shown at once, ease in, pauses, outline, lines round the word. It is a list as the settings tab is, a name on one side and its control on the other, with the app's switches in place of tick boxes, and the speed and the text size can be typed where they are shown; on a phone it is no longer a narrow column of buttons one over the other.
* On a phone the reader is no taller than what it shows, and with no lines round the word it was too low for its panel: the rows were pressed into each other. The reader is now made taller while the panel is open, as far as the window has room, and a row keeps its height in any case.
* The lines round the word are dimmed alike on both sides when the reading is started by a click or a tap on one of them. A side still shows through while it is pointed at, once the pointer comes onto it.
* The settings tab draws its rows itself: one plain list with a thin line between two rows, whatever a theme makes of the rows of the app's settings. The speed stands in one line with its slider. A slider is the app's own, so its track is filled as far as its handle in versions of the app that fill it. Beside a slider stands what it is set to, once, in a field that can be typed over; what is typed is set to the nearest step, and the slider keeps its length while it is dragged. A pause is set as the time it adds to its word, typed in milliseconds at the speed that is set and said in words, the measure in which it is kept; it used to be shown as how many times as long the word was held, with the whole time of the word beside it. The pauses on one word are added or multiplied by one of two buttons, and the row says in milliseconds what either way comes to. A colour offers the way back to the theme's once one has been chosen.
* The line of headings at the top of the reader is called the outline, in the reader, in the settings and in the code. A switch that hid it under its former name is not carried over: the outline shows again until it is switched off once more.
* The Shortcuts group of the settings gave the Up and Down arrows as faster and slower. Alone they step through the headings; the speed takes Shift with them. The group lists every key of the reader as it acts.
* On a phone the reader could not make the text smaller than 20 px, though the settings allow 12, and its button for smaller text made a text under 20 px larger. The reader, the settings and the file of settings now go by one table of limits.
* A change made in the settings while the reader is open shows in the reader's panel, and a change made in the reader shows in the settings where they are open beside it.
* Where the app shows its settings in a window of their own, the font suggestions appear in that window.
* On a touch screen the two buttons at the top of the reader are plain to see; they used to be faint until a pointer came over them.
* A setting that a device keeps for itself says so beside its name in the settings, with a small picture of the device.
* The app's own close button no longer lies over the reader's settings button. Newer versions of the app put one in the corner where that button stands; the reader shows its own beside the settings button instead.
* A very long word with a hyphen or a bracket in it could, at the smallest size, run out of the area at its end while room was left before its start. The letter the eye rests on is now taken on the far side of the sign where that keeps the whole word in view.
* The pauses that fall on one word are added up. They used to be multiplied, so that a pause was the longer the more others fell on the same word: the last word of a paragraph that also ended a sentence was held 6.25 times as long as a word, and is held 4 times as long now.
* The pause for a long word grows with the word: the pause that is set for 9 to 12 letters, and as much again for every four letters more, up to 40. Every word of more than eight characters used to get the one pause, and the signs on a word were counted as letters of it. A link gets the pause of a word of 9 to 12 letters.
* With words selected in a note, reading from the cursor starts at the first selected word. It used to start where the selection was drawn to, which is after the last selected word when it is drawn forwards. The line shown for "Read selected text" is the line the selection starts on.
* In the reader, the first word of a callout's title carries the icon and colour Obsidian gives the callout's type. The icon stands beside the word and shrinks with it when a long word is made smaller to fit. It used to be an emoji on a line above the word, which pushed the word below the focus band and partly out of view. No emoji is left in the plugin.
* The focus band is fitted to the font and the font size in use, and stands still from word to word. Every measure of it is a part of the font size, so that it looks the same round small text as round large: the room between the two ticks is the height of the font's letters and figures with a fifth of the font size clear above and below, and a tick is a third of the font size long. The band used to be 96 pixels whatever the font and its size, too little for large text and too much for small. In a common sans-serif, letters with tails in a first-level heading reached into the ticks from a text size of 40 pixels and were cut off from 64 (in plain text, from 64 and from 96); at 32 pixels, the size a phone starts with, the ticks stood further from the tallest letters than half the height of those letters.
* The line under the letter the eye rests on shrinks with text smaller than 32 pixels, so that it stays clear of the tick below it.
* A word stands in the middle of the band by its letters. A browser centres a line of text on the ascent and descent that the font declares, which leaves the letters of most fonts under the middle; they are raised by the difference, measured for the font in use.
* A heading or a callout title is shown at its step up from the text size as far as its letters stay clear of the ticks, and at the largest size that does where the step would take them past. At the default size in a common sans-serif a first-level heading is shown at about 61 pixels, where the step asks for 72.
* A word that holds more than plain letters and figures (a bracket, a capital with an accent, a sign from another font) is made smaller where it would cross a line of the band, or a tick at the letter the eye rests on. Words of plain letters and figures are never resized for their height, so the size does not pulse from word to word.
* The band takes no more than two fifths of the height of the window. A font size that asks for more, as the largest sizes do on a phone held sideways, is brought down for every word alike.
* A word is set as ordinary text and no longer letter by letter in boxes of their own: a mark stays on its letter, a character stored in two code units stays whole, and letters that join in their script are joined. A script written from right to left is set from right to left, and in a text that is mainly in such a script the focus mark and the fade for the words that follow change sides. Persian and Arabic words used to be shown as separate letters in the order of a left-to-right script.
* The fade at the side of the word area begins behind the word the eye rests on. It used to lie over the last letters of a long word, which were dim or lost. A word too long for the area at the smallest size still runs out into the fade.
* The letter the eye rests on is taken one place further into the word for every four characters the word has, without limit. It used to stop at the fifth letter, so that a long word stood almost wholly to one side of the focus mark, was made very small to fit there, and lost its end where it still did not fit. Words of up to 17 characters are shown as before; longer ones are shown larger.
* A link (a word with `://` in it, or one that begins with `www.`) keeps the size of the text. It used to be made as small as `Minimum token font size` allows, and still ran out.
* A word that does not fit the area even at the smallest size, and a link too long for it, start at the edge of the area and run out at their end, with the letter on the mark taken as far into the word as that needs. A word that does not fit is no longer made larger where the smallest size is set above the size of the text.
* The lines of text round the word are as many as the window has room for. More used to be shown than fitted, which pushed the controls out of a short window: two extra lines did so on a phone held sideways. The control for the number of lines inside the reader stops at what fits, and so do the sliders in the settings once the reader has been open on the device.
* In a window too low for the reader even with no lines of text round the word, the band and the text in it are made smaller until the reader fits, as far as the smallest font size, and the message shown before reading is cut down to what the window has room for. The reader used to be taller than such a window, and the window had to be scrolled to reach the controls: a desktop window lower than about 345 pixels at the default font size, or lower than about 435 at the largest.
* The row of control buttons stays inside a window narrower than itself (about 356 pixels): the buttons give way, where the two outer ones used to be cut by the edges of the window.
* The word is drawn again when the font size is changed, when a font finishes loading and when the window changes its size. After a change of window size the word used to stay where it was until the next word, off the focus mark by up to some hundred pixels in a chunk.
* The message shown before reading starts is no longer cut at the foot. It wraps in a narrow window, and a long file name ends in an ellipsis.
* The reader sets the height of the band and the length of its ticks on the word area (`--foveafocus-focus-band`, `--foveafocus-focus-tick`). The variables `--foveafocus-focus-band-height` and `--foveafocus-focus-dash-block`, which nothing read, are gone.
* The plugin's description is its own, and the manifest names one author.
* PDF.js is no longer bundled; the copy that ships with Obsidian is used.
* Settings are no longer saved on every word displayed.
* The reader takes its colours from the theme unless colours are chosen in the settings. It used to start with three fixed colours (a dark background, white text, a blue letter); a setup that still holds exactly those three is taken as having chosen none.
* The highest speed is 2000 words a minute. It was 5000, at which a word is shown for less time than a common screen takes to draw a frame.
* Class names, CSS classes and CSS variables carry the plugin's own name (`foveafocus-…`, `--foveafocus-…`). A CSS snippet written against the earlier names needs the same change.
* `npm run build:vault` and `npm run dev:vault` read the path of the vault's plugin folder from `.vault-plugin-dir`, a file that is not tracked, or from the environment variable `FOVEAFOCUS_PLUGIN_DIR`. The path is no longer written in `package.json`. Both copy `styles.css` and `manifest.json` into that folder with the bundle, and `dev:vault` copies them again when they change.
* The reader's window takes the reader's own background up to its edge and draws no focus ring when it opens. On phones the app's frame round a modal and the ring showed as an outline in another colour.

### Removed

* The command "PDF: write debug report", so that no build carries a path from the machine it was made on. Helpers that were there for debugging only.
* The earlier PDF pipeline, the fixture debug command, unused view and engine code, unused styles, the contributing guide of the original, the install script and the version-bump script.

---

## v2.0.1 — Font Picker UI update

### Added

* Installed-font dropdown for **Font Family** setting (Obsidian-style suggestions).
* Single-click behavior: focusing/clicking the field opens the font list immediately.
* Keyboard support in the dropdown: ↑/↓ to navigate, Enter to select, Esc to close.
* Viewport-aware dropdown positioning (opens above when near the bottom of the screen).

### Changed

* Replaced the native `datalist` font picker with a custom, themed suggestion menu.
* The font list is now **installed fonts only** (no generic/hard-coded entries).

---

## v2.0.0 — Major fork / rewrite (from upstream v1.4.2)

Version 2.0.0 was released from a fork of an RSVP reader plugin by inattendu, taken at its v1.4.2. The plugin has been reworked into a focus-first RSVP reader with a different UI, different navigation model, and a substantially different internal structure. It is maintained independently and is not intended as a drop-in contribution to the original.

### What it is optimized for
- Fast, low-friction “open → read immediately” RSVP in a dedicated modal
- Strong navigation while reading (seek, headings, rewind/forward by time, word stepping while paused)
- Context visibility that matches what you actually see on screen (line-wrapped context, not fixed word counts)
- Stable timing and time estimates that stay consistent with slow-start / acceleration / micropause behavior

---

## UI & interaction changes (high-level)

### Modal “reading page” with blur
The reader opens as a dedicated modal overlay, with the reading view isolated from the editor for distraction-free reading.

### Focus band + ORP anchoring
The center row is the RSVP “focus band” with ORP-style anchoring and a visual focus overlay. Long tokens can shrink-to-fit down to a configurable minimum font size.

### Context panels (before/after)
Optional context panels appear above and below the focus band:
- **Line-based**: they display *N visual lines*, using the browser’s actual wrapping at your current window width.
- Auto-updates on resize so context stays accurate.
- While playing, context is intentionally dimmer; while paused it becomes more readable (and you can “peek” via hover).

---

## Navigation (the big difference)

### Tap/click to play/pause (mobile-friendly)
Tap/click the reading area to toggle play/pause. This is designed to make mobile use viable without needing precise button taps.

### Scroll wheel / trackpad while paused = word stepping
When playback is **paused**, scrolling the mouse wheel / trackpad will step through the text **word-by-word** (no playback). This provides “fine scrubbing” without using the progress bar.

### Progress bar seeking (click-to-jump)
The progress bar supports click-to-jump:
- Click anywhere on the bar to jump to that approximate word index.
- If you were playing, playback continues from that point.
- If you were paused, it stays paused (so seeking doesn’t force playback).

### Progress bar hover tooltip = “where you’ll land”
Hovering the progress bar shows a tooltip that includes:
- Current heading path
- Word index (e.g., 1200/5600)
- Virtual-time position (elapsed/total) based on the same timing model used for playback

### Heading navigation (up/down)
You can jump by heading:
- **Previous heading / Next heading** actions jump to adjacent headings.
- Repeating the action quickly cycles headings (useful for moving through the outline rapidly).
- Headings include Obsidian headings and callout “pseudo-headings” (depending on parsing rules).

### Outline and its menus
At the top:
- The outline shows the current hierarchical position (H1 › H2 › H3…).
- An outline button opens a full outline menu for fast jumps.
- A dropdown provides sibling navigation at the current heading level.
- Jumping via the outline or its menus respects play/pause state (doesn’t unexpectedly start playback if you were paused).

### Time-based rewind/forward (virtual timeline)
Rewind/forward is **seconds-based** (not “N words”):
- Rewind/forward moves by virtual time and remains consistent even with micropause, slow start, and acceleration.
- Forward behaves like “undo” if you rewound into recorded history, otherwise it seeks forward consistently using the same delay model.

### Jump to start/end
One-tap jump to start and jump to end are available in the on-screen controls.

---

## Timing model updates (accuracy + consistency)
A virtual timeline model is used so that:
- Playback timing and time estimates match (no “estimate drift”)
- Micropauses, slow start, and acceleration are accounted for in elapsed/remaining time and progress tooltip time

---

## Settings & profiles
- Separate **desktop vs mobile** profiles (WPM, chunk size, font sizes, context settings)
- Theme-aware colors:
  - highlight/font/background can be set explicitly or left blank to defer to theme/CSS variables
- Micropause is configurable by category (punctuation, paragraph breaks, numbers, section markers, list bullets, callouts)

---

## Not included
- PDF support is not included in this release (planned/possible later).

---

## Compatibility notes
- Settings schema and behavior differ from the original.
- Internal structure diverges significantly.
- Settings from the original need to be set again after switching.
