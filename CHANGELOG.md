# Changelog

## Unreleased

- **LUNA Builder SDK 3.1.3:** `vendor/luna.global.js` is now the 3.1.3 build (was 3.1.2). The manifest drops the unused `engines` field.

## 1.1.0 — 2026-11-30

- **Solid colours:** the accent colour is now one flat colour, without gradients.
- When LUNA closes the window or quits, the Add On now closes its connection to LUNA and stops, instead of staying behind.
- **Closing really closes:** closing the window now unloads the Add On, so LUNA gets its memory back and it opens fresh next time. On Windows, closed windows could come back when quitting LUNA and reopen on the next start.
- The guide's buttons no longer spill out of their box in some languages.

## 1.0.2 — 2026-11-26

- **Fixed on Windows:** LUNA on Windows sizes the page to the window's outer size, title bar and frame included, so the bottom 39 px and the right 16 px were hidden. The page now leaves that space out on Windows, so everything at the bottom and right edges shows in full.
- **Report copy:** Alt-click on the version now always says in the status bar that the report was copied. Where the system clipboard is blocked (seen on some Windows set-ups) it uses a fallback, and if that fails too it shows the report selected so you can copy it by hand.

## 1.0.1 — 2026-11-25

- A short getting-started guide: the first time it opens it asks for your language, then walks
  you through the window in it. The **Guide** button brings it back.

## 1.0.0 — 2026-11-24

- First release: reads a vocal track's level from LUNA's waveform overview and writes the gain
  rides that keep it near a target, on the whole track or a selected range.
- Writes to the track's input **Trim** lane (mono, or left and right on a stereo track), so the
  fader stays free, or to the **Volume** lane.
- Target and threshold by hand or Auto; range ±1 to ±18 dB, amount, and slow, medium or fast speed.
- **Phrase ends:** Keep leaves the natural fall at the end of a phrase alone; Level evens it out.
- **Consonants:** pulls down short loud peaks inside a phrase.
- Points stay inside the control's range; when the rides would pass its top, the whole curve is
  lowered to fit and you are told by how much.
- Before and after preview with the gain curve; Clear in range and Undo.
- Dark and grey themes, seven colours, 7 languages, Alt-click the version for a support report.
