# Oakhum design system and redesign spec

**Status: current.** The living description of the app's shared patterns: a pull request that changes a pattern updates this file (CLAUDE.md, Design consistency and Docs). Parts written as a redesign spec in November 2026 have been built.

Nov 11, 2026 · design review of the then-current build (screenshots `phone-01…17`, `desktop-01…17`) and the spec for the redesign.

This document is for the engineer who implements it. It covers the problems, the rules, the navigation model, tokens, components, every screen, and the order to build it in. Where it says "keep", the behaviour of the existing code stays as it is and only the presentation changes. Handpan behaviour (chord finding, filters, autoplay, discover, voicings, playlists, layouts, URL hashes) must not change.

---

## 0. Brand: Oakhum

The app is called **Oakhum** (all lower case in the logo: "oakhum"). The brand kit is the owner's *oakhum identity system v1.0* (brand book and SVG/PDF/PNG masters, Nov 2026). The SVG masters and the landscape artwork are in `brand/`; the brand book PDF is kept outside the repo, because everything in the repo is served publicly.

### Logo
- **One traced oak leaf and one outlined lettering system.** Lockups: *horizontal* (leaf + "oakhum", used in the app), *stacked* ("oak" over "hum" under the leaf), *maker mark* (leaf + "hum") and the *leaf* alone. Files: `brand/{horizontal,stacked,leaf_hum,leaf_only}_{ink,oak_olive,clay,cream}.svg`.
- **In the app** the logo comes from one shared helper, `brandLogo({ kind, label })` in `js/brand.js`. It draws the master paths in `currentColor`, coloured by `--brand` (Oak Olive on cream, Cream on ink). Never redraw or copy the paths elsewhere.
- **Rules from the brand book:** keep clear space of at least one lowercase letter height around a lockup. Don't stretch it, add veins, or swap in another tree. Don't bake the logo into the landscape artwork: put it next to the artwork. Below about 20px tall, use the leaf alone.
- **App icon:** the leaf in Cream on Oak Olive (`icon.svg`, `icon-maskable.svg` with the 80% safe zone, PNGs at 180, 192 and 512).

### Colour
| Name | Hex | Role in the app |
| --- | --- | --- |
| Oak Olive | `#4E4B2E` | the logo on cream, selected chips and segments in light, the app icon |
| Clay | `#B3633F` | the accent: marks, the selected tab, chord colour 1, and primary buttons (as `#A65A37`, so white text is 5:1) |
| Ink | `#28271F` | text on cream; the dark theme is built from it (`--bg` `#1C1B16`, cards `#252419`) |
| Cream | `#F2E6D3` | the light theme's page; text and the logo on ink |
| Sage | `#7A7A57` | reserved for illustration and quiet decoration; too low-contrast for text (3.6:1 on cream) |

The brand book calls its values approximations sampled from the artwork. The app uses them as given; tints and shades for surfaces, text and status are derived from them in `styles.css` and checked for contrast (text ≥ 4.5:1 on its surface).

The four **chord colours** are earth tones that stay apart from each other in both themes: Clay `#B3633F`, Ochre `#C9962E`, Sage-teal `#5A968B`, Heather `#9A7DB6`.

### Type
- **Oakhum Text** (Lato 2.0, subset and renamed under the OFL; see `fonts/README.md`), 400 / 500 / 600 / 700, self-hosted in `fonts/` and preloaded. The brand book names Lato Regular / Medium for UI and body text, and the logo lettering is based on Lato Medium.
- The type scale, weights and sizes are unchanged (§4).

### Artwork
- **The quiet hero:** an oak on a hill over a river valley, a figure playing under the tree. Supplied without a logo (`brand/hero-wide.webp` 1600 × 900, `hero-wide-800.webp`, `hero-tall.webp` for portrait crops).
- **Instrument pictures:** one per instrument, the same earthy, textured style as the brand (warm clay, aged metal, wood, muted olive): `brand/instruments/handpan.webp`, `ocarina.webp`, `tongue-drum.webp`, `native-american-flute.webp`, `recorder.webp`, `kalimba.webp`, each 512 × 512 with a transparent background. Cut from the owner's sheet (`docs/design/instrument-thumbnails-sheet.webp`) by `scripts/cut-instrument-thumbnails.py`. The website's instrument list (`site/src/lib/pictures.ts`, by slug) and the app's setup tiles (`SETUP_TILES` in `js/app/views/setup.js`) show them; a new instrument gets its picture in the same style, added to both.
- **The website hero (Hero A):** the same landscape redrawn with more sky for words to sit on: `brand/hero-sky-wide.webp` (1774 × 887, from 768px; `hero-sky-wide-900.webp` for small uses) and `brand/hero-sky-tall.webp` (1024 × 1536, phones). The agreed look is `docs/design/hero-a-reference.webp`: the header on a solid cream band above the picture, the picture full bleed, the headline, text and two buttons top left in ink on the open sky (kept clear of the tree, no halo or box behind the words), and "Try it right here: tap a chord below" pointing down to the playable handpan.
- It is used once, at the top of the first-run Welcome (`.brand-hero`: artwork, then the logo, then one line). Keep it quiet: no text on the picture, no second use on working screens.

### The website
The website (`site/`, Next.js + Sanity) uses the same brand: Oakhum Text, the cream page, ink bands, Oak Olive buttons on cream and a lighter Clay (`#D98A63`, ink text) for the call to action on ink. Its tokens are in `site/src/app/globals.css`, with contrast checked by its tests. The handpan picture on the site is the app's own drawing (`js/pan.js` + `css/pan-drawing.css`, shared), so a change to the pan shows on both. Every instrument on the website has the same playable demo (its picture from the app's engine, chord buttons that play and light the chord); a new instrument plugs its picture into it. See "Adding an instrument" in the root CLAUDE.md.

Pages are built from shared sections, so a new page (like `/makers`) reuses them instead of copying markup: `Steps` (numbered cards on a band, with an optional note under them), `Reasons` (a title on the left, title-and-text reasons on the right; `band={false}` when the next section is a band), the playable `HandpanDemo` on an ink band, `Faq`, `ChordButtons` (the row of chord buttons under every demo), `Problem` (the 404 and error pages) and the ink call-to-action band. `Steps` can show the app's own screen under each step: real screenshots in `site/public/shots`, taken by `site/scripts/app-shots.mjs`, never mock-ups. Every word comes from a Sanity document (a singleton per page, with seed text in `site/src/content/seed.ts`).

### Theme
- Both themes are brand themes: **cream** (light) and **ink** (dark). New users get `auto`, which follows the phone's setting. A saved choice still wins.

---

## 1. Diagnosis

Ranked by how much each one costs a player using the app on a phone on a stand, with one hand free.

1. **There is no navigation model, only breadcrumbs.** Every screen starts with a breadcrumb of red back-links (`← Scales / ← D Kurd / Chords`, phone-08). The handpan layout editor can only be reached from a breadcrumb link. The ocarina views use three small pills floating at the top right (phone-10, 11, 13), and on a phone they drop to a second line. Practice mode, the most valuable ocarina feature, only appears after you choose a playlist in the third dropdown of the Chords toolbar (phone-11). The playlist screen's back link says "← Scales" even when you came from My instruments (phone-09, desktop-09). The brief's "the instrument name in the header opens My instruments" is missing.
2. **Toolbars are full of controls you set once.** The handpan Chords header has five buttons (Rotate, Flats, Do-Re-Mi, Discover, Copy URL) that push the phone page to 429px wide, so the whole page scrolls sideways at 390px (phone-08 is 429px wide). The ocarina Notes toolbar has eight controls on two lines (R4 L1, mm, ✋ Fingers, ♭ Flats, …, phone-10). "♭ Flats" appears on four different screens, while solfège only appears on one. The brief puts these in Settings, and there is no Settings screen.
3. **Red means everything.** The accent #CD4C38 marks primary buttons, selected chips, active tabs, the selected chamber count, every included note, toasts, the "blow" mouthpiece and changed holes. On the ocarina design screen there are 13 red elements at once (phone-04), so the eye can't tell a selection from an action, or which button to press.
4. **Text is too small and too faint to read from a stand or in daylight.** The muted colour `#4d7560` on `#090f0d` has a contrast of about 3.7:1. It's used for 10–12px text: family badges, hints, builder step names, chord types and the legend (phone-05, 10, 13). Body text is 13–14px, and pills and small buttons are 12px. There is no light theme for playing outdoors.
5. **Touch targets are under 44px.** Pills are 24–28px tall, `btn-sm` is about 28px, and the instrument card's delete × is about 20px in the corner of a tappable card (phone-05). The playlist reorder chevrons are 22px (phone-09), and builder step labels are 10px.
6. **Long, flat pages with nothing to hold onto.** The handpan step of the wizard is a 6983px column of 70 cards (phone-02). The catalogue is 8850px, with the sync bar and "My layouts" in the middle (phone-06). Ocarina Chords is 4710px (phone-11). On Set up, 12 dropdowns are followed by 13 reading rows (phone-16). Search never stays on screen, and nothing is grouped or collapsed.
7. **The tuner covers what you're recording.** The floating tuner panel sits on top of the "All holes closed" row and its record button, which is the row you're filling in (phone-17, desktop-17). The 🎤 record buttons only work once the tuner is already on (the first tap shows a toast asking you to tap again). The 🎤 and ✋ emoji don't match the SVG icon set and render differently on each platform.
8. **Desktop wastes space.** The ocarina views are capped at 720px, which leaves about 40% of a 1280px screen empty (desktop-10, 12, 13, 15). On desktop handpan Chords, the detail column is so narrow that "C Add9" wraps onto two lines and the notes onto four (desktop-08). Home shows three cards in the top left of an empty page (desktop-05).
9. **Global things are duplicated and out of place.** The sync email field sits on Home and on the catalogue (phone-05, desktop-06). "My layouts" on the catalogue repeats the handpan instruments on Home. The playlists strip appears on both screens. Toasts sit bottom-right and stay through unrelated steps ("D Kurd added" while designing an ocarina, phone-04). "✓ Saved" looks like a button but is a status (phone-07).
10. **The wizard asks too much at once.** Families are small pills, and "Next" is disabled with no explanation (phone-01). The ocarina design step shows the same thing twice: nine note-window pills and then the note chips (phone-04). The name field is a bare underline at the bottom.

## 2. Principles

1. **The instrument is the hero.** The pan drawing or the fingering diagram gets the most space and the best position. Controls sit around it, never in front of it.
2. **One accent, one meaning.** Red is for the primary action and for "do this now" on the instrument (blow here, this hole changes). Selection uses a neutral high-contrast fill. Status uses green and amber.
3. **Within thumb reach.** On a phone, navigation and the main action of each screen sit in the bottom third. Targets are at least 44×44px.
4. **Put each control where the brief's rule puts it.** If it changes while you play, it's on screen. If it's set once per instrument, it's in the instrument's ⋯ menu or its Build/Set up tab. If it's set once ever, it's in Settings.
5. **Readable at arm's length.** Body text is at least 15px and nothing is under 12px. Text contrast is at least 4.5:1. There's a light theme for daylight.
6. **One pattern everywhere.** Handpan and ocarina share one app bar, one tab bar, one list row, one sheet and one record field, so the two sides feel like one app.

---

## 3. Information architecture and navigation

### Screen map

```
Setup (first run, or Add instrument)        #setup: What do you play? (tiles), the same steps and frame for all.
                                             Handpan, tongue drum, kalimba: Play my notes (default) / I know my
                                             scale (key) → Ready. Ocarina, flute, recorder: Which one do you have?
                                             (its type) → Do you know its key? (or "I don't know: listen", or
                                             "play it my own way") → Ready: a wind instrument's fingerings come
                                             from its type's published chart, which listening alone can't tell.
                                             A type without a chart yet → "Set up note by note" (the wizard's step)
Wizard (ocarina and flute, note by note)    full screen, own bottom action bar
Home = My instruments                        #  (empty hash)
 ├─ Try a scale (catalogue, unsaved)         (existing selector view)
 ├─ Settings                                 #settings
 ├─ A playlist's screen                      (#prog/<id>)
 └─ Instrument ─ tabs (bottom tab bar)
     Handpan:  Chords · Songs · Playlists · Pan         /handpan/<slug>[/chords|/songs|/playlists]
     Ocarina:  Chords · Songs · Playlists · Notes · Build | Set up      #i/<id>/<tab>
         └─ Practice (full-screen focus view, entered from Playlists)
Sheets (overlays): instrument menu (⋯), Share, Add to playlist, Filters, Related chords,
                   Note picker, Which finger is which, Confirm delete, Hole fingers
Tuner: docked strip, can be switched on from any instrument or builder screen
```

### App bar (every screen except the wizard and Practice)

One sticky bar, `--appbar-h` 56px plus the top safe area, background `--bg`, with a 1px `--border` bottom edge. It has three slots:

| Slot | Home | Instrument (any tab) | Deeper screen (Settings, a playlist, Try a scale) |
| --- | --- | --- | --- |
| Left | title "My instruments" | **instrument switcher**: name + chevron-down, opens Home | back icon button (chevron-left) + title |
| Right | tuner icon button, settings icon button | tuner icon button, ⋯ menu icon button | tuner (except Settings), ⋯ where the screen has actions |

- **Switcher.** A 44px-tall button with the instrument name in `--fs-17`/600, cut off with an ellipsis, a 16px chevron, and `max-width: calc(100% - 3 × 44px)`. Tapping it goes to Home (`back-home`). That's two taps to switch: name, then the other instrument. An unsaved handpan from Try a scale shows a "Not saved" badge after the name. A shared instrument shows its public ID badge.
- **Back.** Back always goes to the screen this one was opened from, using the browser history the app already pushes. When there's no history entry (a deep link), it goes to the logical parent: Home for an instrument, Settings or playlists, and the instrument for Practice. This fixes "← Scales" on the playlist screen.
- **⋯ instrument menu** (a sheet on phone, a popover on ≥600px), as a list of rows:
  - Share… (code, link, QR). Not shown on shared instruments.
  - Copy link to this chord (handpan only; the existing `copy-url`).
  - Which finger is which (ocarina and flute; the existing `oc-hand-open`).
  - Settings.
  - Remove instrument (danger; opens the confirm sheet). Not shown for unsaved or shared instruments.
- On desktop (≥1024px) the instrument tabs sit in the middle of the app bar (see below), and the bar holds switcher | tabs | tuner + ⋯.

Breadcrumbs (`.breadcrumb`) are removed everywhere.

### Instrument sub-views: bottom tab bar on phone, top tabs on desktop

**Phone and tablet (<1024px):** a fixed bottom tab bar, `--tabbar-h` 64px plus the bottom safe area, with 2–4 equal-width tabs, each a 24px icon over a 12px label. The thumb reaches it, and it's always visible, so moving between Notes and Chords is one tap.

**Desktop (≥1024px):** the same tabs move into the app bar as text tabs (40px tall, 2px accent underline on the selected tab), and the bottom bar is hidden. The DOM is the same, and a media query moves it: render the tabs once inside the app bar and position them `fixed; bottom: 0` below 1024px.

Every instrument has the same tabs in the same order (`instrumentTabs` in `js/app/views/instrument.js`, one function for both shells; `docs/navigation-redesign.md` has the reasoning): the three things people come for, then the instrument's own tab.

| Family | Tabs (in order) | Opens on |
| --- | --- | --- |
| Handpan, tongue drum, kalimba (saved) | **Chords** · **Songs** · **Playlists** · **Set up** (the `editor` view, with the "Your handpan" card) | Chords |
| The same, unsaved (from a link or Play something else) | Chords · Songs · Playlists · **Pan** (Drum, Kalimba) | Pan (a link without a tab lands in the editor) |
| Ocarina/flute, traditional or calibrated | Chords · Songs · Playlists · **Notes** | Notes |
| Ocarina, scale-built | … · Notes · **Build** | Build while `build.stage !== 'done'`, otherwise Notes |
| Ocarina, custom | … · Notes · **Set up** | Set up until calibrated |
| Shared by code (read-only) | Chords · Songs · Notes | Notes |

- **Set up is on every instrument that is yours**, whatever it is: an ocarina or flute you saved has Notes and Set up (its name and photo, where the holes are, which finger covers which, your own fingerings); a saved handpan, tongue drum or kalimba has Set up in place of Pan (the same picture and notes, with the same "Your …" card, `instSetupCardHtml`). One you are only trying has no Set up: Save puts it in My instruments.
- **A maker's tuning stays as it is.** The notes of a catalogue scale are not edited in place (no shell steppers, no Move notes). **Make my own copy** (`clone-layout`, was "Customize") turns it into "My D Kurd", a tuning of your own where notes can be changed, added and, on a handpan, moved to where they are on yours.
- **One app bar** (`instrumentAppBar`, replacing `handpanAppBar` and `ocHeader`): the switcher, the Not saved badge, tuner and ⋯, the tabs, and under it the banner of an instrument that is not kept yet. The banner is on every tab of every instrument (it was only on a handpan's Pan tab).
- Chords, Songs, Playlists and Notes only appear when `playableMidis(inst).length > 0`.
- **Songs** (`songsTabHtml`): Songs to learn (`songsSectionHtml`), then one row, "Paste a chord sheet", for a song whose chords you have. A guest plays a pasted chord sheet without an account: the last button of the sheet says **Play it** (signed in: **Save playlist**), the playlist is kept in this tab like all guest work, and its screen shows the shared "Not saved" banner (`notSavedBannerHtml('prog-keep')`), whose Save opens the save sheet. A wind instrument being tried (opened from a link) is a target for a chord sheet too, as a scale being tried is.
- **Playlists** (`playlistsTabHtml`): the one kind of list, §6.9. It is where Practice is started (ocarina) and where a playlist starts playing (handpan). Songs are no longer under it.
- Links: `/…/songs` and `/…/playlists` on every family (`LINK_TABS`; ocarinas and flutes had no playlists link before).

### Current instrument and switching

- Home lists instruments, most recently played first (`touchInstrument` order, unchanged). With exactly one instrument, the app opens straight into it (unchanged).
- From anywhere inside an instrument, tapping its name in the app bar opens Home, and tapping another instrument opens it.
- Try a scale is a row on Home ("Try another scale"). It opens the catalogue, and picking a scale opens an unsaved handpan with the same tabs. A "Not saved" banner under the app bar has a **Save to My instruments** button (`save-layout`).

### The microphone: three words

Three things use the microphone, and the word says who is making the sound (docs/navigation-redesign.md §4). Use these words and no others:

| Word | Who makes the sound | What Oakhum does | Where |
| --- | --- | --- | --- |
| **Tuner** | you, one note | says how sharp or flat it is | the app bar (tuning fork), the builder, set-up readings |
| **Play my notes** (also "Play again", "Play the note", "Play its lowest note") | you, your instrument's notes | works out the instrument, scale, key or note | setup, the scale catalogue, the note picker, a flute's or ocarina's key |
| **Listen** | music around you | names the chord it hears and shows it on your instrument | Chords › Listen, and only there |

"Listen" is not used for the first two, and "tuner" is not used for the second.

### Where the tuner lives

- There's a **tuner icon button (a tuning fork, `tuning-fork`; the microphone icon is kept for buttons that start listening) in the app bar** of every instrument screen, Home, playlist detail and Practice. In the Builder and Set up it's the same app-bar button, so it's "on every instrument and builder step" without repeating it in the content. When the tuner is on, the button shows its pressed state (`aria-pressed="true"`, `--accent-soft` background, `--accent-text` icon).
- While the tuner is on, a **docked tuner strip** (spec in §5.13) sits directly above the tab bar. Without a tab bar it sits at the bottom edge, and on desktop it floats at the bottom of the content column. The page gets matching bottom padding, so the strip never covers content.
- Every Hz field has a record button that turns the tuner on by itself if needed (§5.3). Users never have to "turn on the tuner, then tap again".

### Settings: where it lives and what's in it

Settings opens from the gear icon on Home and from the ⋯ menu on any instrument. The route is `#settings`. It's a single scrolling page of grouped list rows (no sub-pages except Clay bodies). Its contents, in this order:

| Group | Row | Control | Stored as (existing pref unless marked new) |
| --- | --- | --- | --- |
| **Display** | Theme | segmented: Dark · Light · Auto | `theme` (new, default `dark`) |
| | Note names | segmented: Sharps (C#) · Flats (D♭) | `useFlats` |
| | Note style | segmented: Letters (C D E) · Solfège (Do Re Mi) | `useSolfege` |
| **Handpan** | Ring orientation | segmented: Standard · Rotated | `ringRotated` (also on the pan itself, see §6) |
| **Fingering diagrams** | Finger labels in holes (R4, L1, LT) | switch | `showFingers` |
| | Hole sizes in mm | switch | `showSizes` |
| | Which finger is which | row › opens the hand sheet | (`oc-hand-open`) |
| | Show the diagram legend again | row button | resets `ocLegendSeen` and `handLegendSeen` |
| **Tuning** | ~~A4 reference~~ | deferred by the owner's decision: no setting for now, A4 is 440 Hz everywhere | (none; see §7 step 15) |
| | Clay bodies | row › Clay bodies page: list with name and shrinkage %, editable | `getClayBodies` / `saveClayBodies` |
| **Makers and shops** | One row: "For makers and shops" (or "Your maker page" with its status); a count badge for admins when requests or reports wait | row › `#maker` | `makerSettingsHtml` (docs/makers-programme.md) |
| **Account** | Guest: Sign in (opens the save sheet), Privacy notice. Signed in: email and sync status (pending changes), Offline ready, Export my data, Privacy notice, Sign out, Delete account | `accountSettingsHtml` (docs/free-to-play.md §7, §8) | |
| **About** | Version, "Check for updates" | row | (`checkForUpdates`) |

In the brief's terms: scale filter, chord filters, voicing, play and tuner stay on screen. Scale, transpose, gu notes, chamber count, clay body for this build and window sizes stay in Build. Type, key, name, ID and QR live with the instrument (⋯ menu and Share sheet). Everything in the table above is set once.

### Capability map (nothing is lost)

| Existing control (action) | New home |
| --- | --- |
| `add-instrument`, `other-instrument`, `open-instrument`, `delete-instrument` | Home: button, row, row tap, row ⋯ → confirm sheet |
| `auth-*` (sync bar) | Settings › Sync |
| `load-saved`, `delete-saved` ("My layouts" on the catalogue) | Removed as a duplicate: every saved layout is already a handpan instrument on Home (`syncHandpanInstruments`), opened and removed there |
| `open-playlist`, `open-playlist-chords` (playlist strip) | Home › Playlists section and the instrument's Playlists tab: row = detail, ▶ = play |
| `filter-notes`, `select-scale`, scale search | Try a scale |
| `toggle-flats`, `toggle-solfege`, `oc-toggle-fingers`, `oc-toggle-sizes` | Settings |
| `toggle-rotation` | Rotate icon button on the pan drawing (Chords and Pan) + Settings |
| `shell-mode`, `adjust-capacity`, `clone-layout`, `save-layout`, `pick-note`, custom name | Pan tab |
| `go-chords`, `back-editor`, `back-selector`, `back-home`, `oc-tab` | Tab bar, app bar back and switcher |
| `copy-url` | ⋯ menu › Copy link to this chord |
| `chords-mode`, `discover-*` (handpan), `oc-id-*` (wind) | Chords › All chords · Tap notes · Listen |
| `chords-filters-open/close/clear`, `chords-count`, `chords-root`, `chords-category` | Chords › Filters sheet (plus an "Edit" link in the Now playing bar) |
| `filter-root` | Chords › root chip row |
| `select-chord`, `play-chord`, `play-scale`, `show-playlist-picker`, `update-playlist-entry`, related chips | Chords › selected-chord bar and its "More" sheet (inline on desktop) |
| `toggle-playlist-chord`, `show-new-playlist-input`, `confirm-new-playlist` | Add to playlist sheet |
| `oc-scale-filter`, `oc-play-scale`, `oc-select-note`, `oc-play-selected`, `oc-legend-dismiss` | Ocarina Notes |
| `oc-hand-open/close` | ⋯ menu, Settings, and the hand icon beside the moves line when finger labels are on |
| `oc-category`, `oc-chord-toggle`, `oc-voicing`, `oc-play-arp`, `oc-play-note`, `oc-play-pair`, `oc-show-playlist-picker` | Ocarina Chords |
| `oc-practice-start/next/prev/stop` | Playlists tab ▶ Practice; Practice screen |
| `share-instrument`, `share-copy`, `share-close`, `shared-add` | ⋯ menu / Home row ⋯ → Share sheet; shared banner |
| `tuner-toggle` | App bar mic |
| `b-*`, `s-*`, `b-record` | Build and Set up tabs; record field |
| `wizard-*` | Wizard |

---

## 4. Tokens

Replace the current `:root` block in `styles.css` with the block below. The **legacy aliases** at the end keep every existing rule working, so step 1 of §7 changes the look without touching any selector. Remove each alias once its last user has gone.

The theme is set on `<html data-theme="dark|light|auto">` from the `theme` pref, and `auto` follows the OS. The JS that sets the attribute also updates `<meta name="theme-color">` (`#1C1B16` dark, `#F2E6D3` light). The default is `auto`.

**The pan drawing follows the theme** (changed at the owner's request; it used to stay dark). `pan.js` draws with `--pan-*` tokens: dark bronze in the dark theme, a warm bronze shell with darker lines on cream in the light theme (`--pan-stage` behind it). The four chord colours are the same in both; the faint and other-octave note colours have light-theme versions. The fingering diagram follows the theme too.

The token **names** and roles below are the system; the **values** live in one place, the `:root` blocks at the top of `styles.css` (dark in bare `:root`, light in `[data-theme="light"]` and again in the `auto` media block, which must stay identical). Since the Oakhum brand (§0) they are the Oakhum palette. The earlier herbe values (green-black and red) are in git history before the Oakhum PR.

| Group | Tokens | Role |
| --- | --- | --- |
| Type | `--font`, `--fs-12…32` / `--lh-*`, `--fw-*`, `--tracking-overline` | Oakhum Text (Lato 2.0); 12px minimum |
| Spacing | `--space-1…16` | 4px grid |
| Radii | `--r-xs…lg`, `--r-full` | square-first: 2/4/8/12px |
| Sizes | `--touch`, `--control-h`, `--field-h`, `--appbar-h`, `--tabbar-h`, … | 44px touch minimum |
| Motion | `--dur-1…3`, `--ease-*` | zero under reduced motion |
| Surfaces | `--bg`, `--surface-0…3`, `--border`, `--border-strong` | page, sunken, card, input, pressed |
| Text | `--text-1…3`, `--text-disabled` | titles, body, meta (all ≥ 4.5:1 on their surfaces) |
| Accent | `--accent`, `--accent-fill(-hover/-press)`, `--on-accent`, `--accent-text`, `--accent-soft` | Clay: marks, primary buttons, accent text |
| Selection | `--selected-bg`, `--on-selected` | selected chip, segment, switch: Oak Olive on cream, Cream on ink |
| Brand | `--brand` | the logo's colour |
| Status | `--success`, `--warning`, `--danger` (+ `-soft`, `--on-danger`), `--focus` | in tune, near, errors, focus ring |
| Moves | `--move-lift`, `--move-cover`, `--hole-covered`, `--hole-open` | fingering diagrams |
| Pan | `--pan-*`, `--note-*`, `--chord-c0…c3` (+ `-stroke`, `-text`), `--alt-c*-text`, `--faint-*` | the pan drawing and chord colours |
| Elevation | `--e-1…3`, `--scrim` | |

**Base rules:** `body { font: var(--fw-regular) var(--fs-15)/var(--lh-15) var(--font); color: var(--text-2); background: var(--bg); }`. Headings and values use `--text-1`. Numbers that change (Hz, cents, counts) use `font-variant-numeric: tabular-nums`. Text inputs use 16px below 1024px (keep the existing iOS zoom rule). Global focus rule: `:focus-visible { outline: 2px solid var(--focus); outline-offset: 2px; }`. Nothing gets `outline: none` without a replacement.

**Breakpoints:** phone <600px, tablet 600–1023px, desktop ≥1024px. Keep the existing landscape rule (`max-height: 500px and min-width: 620px`) for the handpan explorer.

---

## 5. Components

Class names are new, short and unique. Write the render helpers in `js/app/ui.js` with `ui`-prefixed names (`uiAppBar`, `uiTabBar`, `uiSheet`, `uiRow`, `uiField`, `uiHzField`, `uiSeg`, `uiEmpty`). They return HTML strings like the rest of the code, and putting them in `app.js` means `build.py` doesn't change. The names must stay unique across `js/`.

### 5.1 Button `.btn`

| Size | Height | Padding | Font | Icon | Use |
| --- | --- | --- | --- | --- | --- |
| `.btn-lg` | 52px | 0 24px | 17/600 | 20px | Practice Next, wizard and sheet primary on phone |
| default | 44px | 0 16px | 15/600 | 20px | everything else |
| `.btn-sm` | 36px visual, 44px hit area* | 0 12px | 13/600 | 16px | dense desktop rows only (selected-chord card, list trailing) |

\* The hit area grows with `position: relative` plus `::after { content: ''; position: absolute; inset: -4px 0; }`.

| Variant | Rest | Hover (pointer) | Active | Disabled |
| --- | --- | --- | --- | --- |
| `.btn-primary` | bg `--accent-fill`, text `--on-accent` | bg `--accent-fill-hover` | bg `--accent-fill-press`, `translateY(1px)` | bg `--surface-3`, text `--text-disabled`, `cursor: not-allowed` |
| `.btn-secondary` | bg `--surface-2`, 1px `--border-strong`, text `--text-1` | bg `--surface-3` | bg `--surface-3`, border `--text-3` | text `--text-disabled`, border `--border` |
| `.btn-ghost` | transparent, text `--text-2` | bg `--surface-2`, text `--text-1` | bg `--surface-3` | text `--text-disabled` |
| `.btn-danger` | transparent, 1px `--danger`, text `--danger` | bg `--danger-soft` | bg `--danger-soft` | — |

- Common: `display: inline-flex; align-items: center; justify-content: center; gap: 8px; border-radius: var(--r-sm); transition: background var(--dur-1), border-color var(--dur-1);`. Focus uses the global ring. `.btn-block` makes a button full width.
- **Only one `.btn-primary` per visible screen region.** In the current UI, toggles like "R4 L1", "mm" and "♭ Flats" switch to primary when on. That stops: toggles become switches (Settings) or `aria-pressed` icon buttons.
- Icon + label is the default; icon-only buttons use `.icon-btn`.

**Icon button `.icon-btn`**: 44×44px with a 24px icon (20px in dense rows), radius `--r-sm`. Variants: ghost (default: transparent, `--text-2`, hover `--surface-2`) and `.tonal` (`--surface-2` background, 1px `--border`). Toggle state: `[aria-pressed="true"]` gets an `--accent-soft` background and an `--accent-text` icon. Every icon button needs `aria-label` and `title`.

**Icons:** `js/icons.js` gets these 24px stroke icons (Lucide paths, the same style as now): `mic`, `settings`, `ellipsis`, `chevron-left`, `chevron-right`, `sliders-horizontal` (filters), `share-2`, `link`, `hand`, `music` (Chords tab), `circle-dot` (Pan tab), `list-music` (Playlists), `layout-grid` (Notes), `hammer` (Build), `wrench` (Set up), `trash-2`, `square` (stop), `skip-back`, `skip-forward`, `volume-2`, `sun`, `moon`, `info`. They also get three custom family glyphs: `family-handpan` (circle with an inner circle and 6 dots), `family-ocarina` (egg outline with 4 dots and a mouthpiece) and `family-flute` (a long rounded rectangle with 6 dots). The 🎤 and ✋ emoji are replaced by `mic` and `hand` everywhere.

### 5.2 Chip `.chip` and segmented control `.seg`

**Chip** (filter, choice, note): 40px tall (with an 8px gap the rows sit 48px apart, so they're comfortably tappable), padding 0 14px, radius `--r-sm`, font 14/500, 1px `--border-strong`, bg `--surface-1`, text `--text-2`.

- Hover: bg `--surface-2`, text `--text-1`.
- Selected (`.chip[aria-pressed="true"]` or `.is-selected`): bg `--selected-bg`, text `--on-selected`, border the same colour, font 600. **It is not red.**
- Disabled: text `--text-disabled`, border `--border`, with a reason in `title` and as helper text ("Flute (soon)" becomes a disabled tile with the "Coming soon" sub-line).
- Note-off variant `.chip.is-off` (builder note left out): dashed 1px `--border-strong`, text `--text-3`, `text-decoration: line-through`.
- Out-of-window (not tappable) variant `.chip.is-static`: no border, text `--text-3`, `cursor: default`.
- Chip row `.chips`: `display: flex; flex-wrap: wrap; gap: 8px`. Scrolling variant `.chips-scroll`: `flex-wrap: nowrap; overflow-x: auto; scroll-snap-type: x proximity`, with negative side margins equal to `--gutter` so it bleeds to the screen edge, and hidden scrollbars. This is the only allowed horizontal scroll: inside a component, never the page.

**Segmented control** `.seg` (2–4 mutually exclusive options): 44px tall, bg `--surface-2`, 1px `--border`, radius `--r-sm`, padding 2px, `display: grid; grid-auto-flow: column; grid-auto-columns: 1fr`. Segments are 40px, font 14/600, text `--text-2`, radius 3px. Selected: bg `--selected-bg`, text `--on-selected`. Use `role="radiogroup"` with `role="radio"` and `aria-checked` on each segment. Uses: shells (Both/Top/Bottom), Chords mode (Browse/Identify), chamber count, chamber switch in Build, and every Settings choice.

**Switch** `.switch` (Settings on/off rows): a 44×26px track with radius `--r-full`, bg `--surface-3` and a 1px `--border-strong` border. The knob is 20px, `--text-2`, 3px inset. On: track `--selected-bg`, knob `--on-selected`, `transform: translateX(18px)`, `var(--dur-1)`. The whole row is the hit target. Use `role="switch"` with `aria-checked`.

### 5.3 Fields `.field`, select, number, stepper, record field

- **Field wrapper** `.field`: a column with a 6px gap. Label 13/600 `--text-2`, helper 13/400 `--text-3`, error 13/500 `--danger` (and the input border turns `--danger`).
- **Input and select** `.input`, `.select`: height `--field-h` (48px; 44px at ≥1024), padding 0 12px, bg `--surface-2`, 1px `--border-strong`, radius `--r-sm`, text `--text-1` 16px (15px at ≥1024). Placeholder `--text-3`. Hover border `--text-3`. Focus: border `--focus` plus the global ring. Disabled: bg `--surface-1`, text `--text-disabled`. A select gets a custom 16px chevron-down at the right (`appearance: none`, `padding-right: 36px`). The name field (currently a bare underline, `.name-input`) becomes a normal `.input`.
- **Unit suffix** `.input-unit` (`unitInput()` in `js/app/ui.js`): a text field with the decimal keypad (`inputmode="decimal"`, not `type="number"`, which drops "6,8" typed on a comma-locale phone); read it with `decimalValue()`, which takes a comma or a point. The input sits in a wrapper with the unit ("Hz", "mm", "%") absolutely placed at the right in 13px `--text-3`, and the input gets `padding-right: 40px`.
- **Number stepper** `.stepper-num` (transpose, shell capacity): `[−] value [+]`. The buttons are 44×44 `.icon-btn.tonal`, and the value is 20/700 `--text-1`, centred, min-width 56px, tabular. Below that, a 13px helper ("semitones", "9 notes incl. ding · 0 empty"). The − and + buttons are disabled at their limits (existing logic). In a `.list.set-compact` (the builder's Design step, the play-along timing) the stepper sits on its row's right, with the helper under the row's label, so a pair of steppers takes two short rows.
- **Record field** `.rec` (every Hz input: builder readings and Set up). One joined control: `[ input (flex 1, min 96px) Hz ][ mic 48×48 ]`, outer corners `--r-sm`, a shared 1px `--border-strong`, and the button separated by a 1px left border. Render it from `uiHzField(path, value)`, which replaces `hzField`. States:

| State | Look | Behaviour |
| --- | --- | --- |
| Idle, empty | placeholder "Hz", mic `--text-2` | Tapping the mic **arms** the field and turns the tuner on if it's off (no "tap again" toast) |
| Armed / listening | button bg `--accent-soft`, mic `--accent-text`, an 8px pulsing dot (`--accent`, 1s, none with reduced motion), placeholder "Listening…", `aria-live="polite"` | The first `reading.stable` with Hz > 0 fills the field (rounded to 0.1, through `setReading` as today), saves, and disarms. Tapping again disarms. Only one field is armed at a time |
| Captured | value shown; the mic briefly becomes a `check` in `--success` for 1s | The status line below updates |
| No steady note after 8s | helper text "No steady note yet: keep blowing, or type the value" in `--warning` | stays armed |
| Error (mic refused) | helper text in `--danger` with the tuner's error message | disarms |

  This replaces the current two-step `b-record` behaviour (an ocarina-side change only). Typed input still works exactly as today (`b-input`).
- **Status line** `.rec-status` under a reading: 13/600, ✓ + "in tune" in `--success`, "12 cents flat: open it slightly" in `--warning`, "sharp: can't be lowered by filing" in `--danger`. Text comes from `noteAdvice`, unchanged.

### 5.4 Card `.card`

bg `--surface-1`, 1px `--border`, radius `--r-md`, padding 16px (20px at ≥1024), no shadow (`--e-1` only on light theme). Header: optional overline `.overline` (12/600, uppercase, `--tracking-overline`, `--text-3`, 12px bottom margin) or title 17/600 `--text-1`. A tappable card (`.card.is-link`) gets a hover border of `--border-strong`, an active bg of `--surface-2`, and must be a `<button>` or carry `role="button" tabindex="0"`. Cards don't nest: inside a card, use `.divider` (1px `--border`, 16px vertical margin) or plain sections.

### 5.5 List row `.row` and list group `.list`

The workhorse: instruments, scales, chords, playlists, playlist entries, settings, menu items.

- `.list`: a card with zero padding and rows separated by a 1px `--border` inset 16px from the left. `.list-title` above it: overline style, 24px top margin.
- `.row`: `display: grid; grid-template-columns: auto 1fr auto; gap: 12px; align-items: center; min-height: 56px; padding: 8px 8px 8px 16px`.
  - Leading slot (optional): a 40×40 glyph tile (radius `--r-sm`, bg `--surface-2`, 24px icon `--text-2`), or a 48px-wide mini fingering, or a 24px checkbox.
  - Text: title 15/600 `--text-1` (one line, ellipsis); meta 13/400 `--text-3` (up to 2 lines, `-webkit-line-clamp: 2`); optional third line, the same.
  - Trailing: up to 3 × 44px icon buttons, a badge, a count (13/600 tabular `--text-3`, the existing `.chord-count`), or a 20px `chevron-right` `--text-3` when the row navigates.
- States: hover bg `--surface-2`. Pressed: bg `--surface-3`. **Current/selected** (the selected chord, the current note): bg `--surface-2`, a 3px `--accent` bar on the left (`box-shadow: inset 3px 0 0 var(--accent)`), title `--text-1`. Disabled: 0.5 opacity, no pointer events.
- Trailing buttons stop propagation (as `fav-btn` does today).
- **Drag to reorder** (`uiDragHandle()` in `js/app/ui.js`): a list whose order the user sets gets `data-reorder="<action>"`, and each row (a direct child with `data-idx`) starts with a 32px `.drag-handle` (the `grip-vertical` icon, `--text-3`, `touch-action: none`). Dragging the handle lifts the row (`--surface-1`, `--e-2`), the others slide to make room, the page scrolls by itself near the top and bottom edges, and the drop runs the action with `el.dataset.from` / `el.dataset.to`. There is no separate "Order" mode. Keyboard and screen-reader users move a row with its ⋯ (Move up / Move down). Used by a playlist's chords.

### 5.6 Bottom sheet `.sheet` (also the desktop modal) and popover

One component replaces `.modal`, `.picker-modal`, `.share-modal`, the note picker and the hand legend.

- Scrim `.sheet-scrim`: fixed inset 0, `--scrim`, `z-index: var(--z-sheet)`. Tapping it closes the sheet (existing `*-close` actions).
- Phone (<600px): fixed to the bottom, full width, `max-height: 85dvh`, radius `--r-lg --r-lg 0 0`, bg `--surface-1`, shadow `--e-3`. A grab handle (36×4px, `--border-strong`, radius full, 8px from the top). Header 56px: title 17/600 at left, close `.icon-btn` (x) at right. The body scrolls with 0 16px padding. An optional footer is sticky with 16px padding + the bottom safe area, a top border `--border`, and full-width buttons (primary right, or stacked primary above ghost). Enter: `translateY(100%) → 0` over `--dur-3 --ease-out`; leave: `--dur-2 --ease-in`.
- ≥600px: a centred modal, `width: min(480px, 100% - 48px)`, radius `--r-md`, no handle, max-height 80dvh, fading and scaling from 0.98 over `--dur-2`.
- Behaviour: `role="dialog" aria-modal="true" aria-labelledby` points at the title. Focus moves to the first control and is trapped. Esc closes. Focus returns to the trigger. The page under it doesn't scroll (`body:has(.sheet) { overflow: hidden }`).
- **Menu** variant (⋯ menus): on phone, a sheet whose body is a `.list` of rows (icon + label, danger rows in `--danger`). On ≥600px, a **popover**: absolutely placed under its trigger, aligned right, min-width 240px, bg `--surface-1`, 1px `--border-strong`, radius `--r-md`, `--e-2`, rows 44px.
- **Confirm** variant: title ("Remove Blue D Kurd?"), body 15px `--text-2` ("Its readings and build history are removed from this device and from sync."), footer with [Cancel ghost] and [Remove `.btn-danger` filled with `--danger` bg / `--on-accent` text]. This replaces `window.confirm` in `delete-instrument` and `delete-playlist`.

- **Save** sheet (`saveSheetHtml`, docs/free-to-play.md §3): every save a guest makes opens it. A headline and one line matched to what was tapped (`SAVE_TEXTS` in `js/store.js`), "Free · takes seconds · also lets you play offline", Continue with Google / Apple (only when switched on in Supabase), an email field with Send code, then the code in the same sheet, the privacy line, and Not now. A new save action is one entry in `SAVE_ACTIONS`, never a sheet of its own.
- **Offline pill** `.offline-pill` (accounts only): a small `cloud-off` "Offline" chip at the start of the app bar's right slot while offline. **Guest offline card** `.offline-card`: sits where toasts do, with "Remind me when I'm back online" and OK.

- **Guided steps** (`stepFrame` in `js/app/views/wizard.js`): the add-instrument wizard and the beginner setup share one frame: app bar, optional brand hero, "Step n of m", title, text, content and the bottom action bar. A new guided flow uses it, not a frame of its own.
- **Setup tiles** `.setup-tile`: the instrument's picture (brand kit), its name and one hint line; and **root buttons** `.setup-root` for "Which note is in the middle?", the most common first and filled.

### 5.7 Toast `.toast`

Bottom centre, `bottom: calc(var(--tabbar-h, 0) + var(--tuner-h, 0 when the tuner is on) + env(safe-area-inset-bottom) + 12px)`, `width: max-content; max-width: min(420px, 100% - 32px)`. bg `--text-1` (inverted), text `--bg`, 14/500, padding 12px 16px, radius `--r-sm`, `--e-2`. It has an optional action (ghost button, text `--accent` on light / `--accent-fill` on dark, e.g. "Open" after "D Kurd added"). It shows for 3s (5s with an action), fading and sliding up 8px over `--dur-2`, with `role="status"`. **Not red.** Toasts are cleared on view change (the wizard's "D Kurd added" must not follow you to the next step; it shows on Home instead).

### 5.8 Tab bar `.tabbar` and top tabs

- Phone and tablet: `position: fixed; left: 0; right: 0; bottom: 0; height: calc(var(--tabbar-h) + env(safe-area-inset-bottom)); padding-bottom: env(safe-area-inset-bottom)`, bg `--surface-1`, top border 1px `--border`, `z-index: var(--z-tabbar)`. `role="tablist"`. Each tab: `flex: 1`, a column with a 2px gap, a 24px icon and a 12/500 label, colour `--text-3`.
- Selected tab: icon and label `--text-1`, label 600, plus a 24×3px `--accent` bar 6px above the icon (radius full), with `aria-selected="true"`. Hover: `--text-2`. Focus: the ring inset by 2px.
- ≥1024px: the same element sits inside the app bar, centred: `position: static; height: 56px; background: none; border: 0`, with tabs in a row, auto width, padding 0 16px, a 15/600 label, no icon, and a selected 2px `--accent` underline at the bottom edge.
- The content area gets `padding-bottom: calc(var(--tabbar-h) + env(safe-area-inset-bottom) + 16px)` on screens with a tab bar (`body.has-tabbar`), plus `--tuner-h` while the tuner is on (`body.tuner-on`).
- The tab bar is hidden in the wizard, in Practice, in sheets, and while an input is focused on phone (`body:has(input:focus, select:focus) .tabbar { display: none }` below 600px, so the keyboard doesn't push it up over the field).

### 5.9 App bar `.appbar`

`position: sticky; top: 0; z-index: var(--z-appbar); height: calc(var(--appbar-h) + env(safe-area-inset-top)); padding: env(safe-area-inset-top) 4px 0;` bg `--bg`, bottom 1px `--border`. Grid: `auto 1fr auto`. The left slot is the back icon button (44) and/or the title or switcher. The title is 17/600 `--text-1` with ellipsis. The right slot holds up to 3 icon buttons with a 0 gap. On desktop, its inner content is constrained to `--content-max`. Spec of the switcher and slots: §3.

Under the app bar there's an optional **banner** `.banner` for the shared and unsaved states: 48px min height, padding 8px 16px, bg `--accent-soft`, 13/500 `--text-1`, with one right-aligned `.btn-sm` (primary: "Add to My instruments" / "Save").

### 5.10 Empty state `.empty`

Centred, 48px top padding, max-width 32ch. 40px icon `--text-3`, title 17/600 `--text-1`, body 15 `--text-2`, and one primary or secondary button 16px below. Examples: no instruments ("Add the instruments you play" + Add instrument); no chords match ("No chords match these filters" + Clear filters); empty playlist ("Tap ♥ on any chord to add it here" + Go to Chords).

### 5.11 Builder stepper `.bsteps`

- A row of 7 steps, each a 44×44 button holding a 28px circle with its number (13/700). States: **done** = check icon on `--surface-3`, `--text-1`; **current** = `--selected-bg` fill, `--on-selected` text; **future** = transparent, 1px `--border-strong`, `--text-3` (still tappable: `b-stage` lets you jump, unchanged). Steps are joined by 2px `--border` lines (done: `--text-3`). `role="list"`, with `aria-current="step"` on the current step and `aria-label="Step 3: Voice and drill"` on each.
- Phone: no labels under the circles. 7 × 44 = 308px, which fits in 328px at 360 wide with the lines shrinking. Below the row: "Step 3 of 7" 13 `--text-3`, and the stage title at 20/600 `--text-1` with its qualifier ("leather-hard") in `--text-3`.
- ≥600px: a 12/500 label under each circle (`STAGE_TITLES` up to the parenthesis), `--text-3`; the current one is `--text-1`.

### 5.12 Badge `.badge`

20px tall, padding 0 6px, radius `--r-xs`, 12/600, uppercase, letter-spacing 0.04em. Variants: `.badge` neutral (bg `--surface-3`, `--text-2`), used for family on rows and "Not saved"; `.badge-accent` (bg `--accent-soft`, `--accent-text`), used for "Your test hole" and "Together" (two-note pair); `.badge-success` / `.badge-warning` (soft background, matching text), used for "Building 3/7" (warning) and "Calibrated" (success). There's at most one badge per row. The current `.family-badge` and `.oc-badge` become `.badge`.

### 5.13 Tuner strip `.tuner`

Docked, never overlapping content (§3).

- Phone and tablet: `position: fixed; left: 0; right: 0; bottom: calc(var(--tabbar-h) + env(safe-area-inset-bottom))` on screens with a tab bar, and `bottom: env(safe-area-inset-bottom)` otherwise. Height `--tuner-h` (72px), bg `--surface-1`, top border 1px `--border-strong`, `--e-2`, `z-index: var(--z-tuner)`.
- ≥1024px: `left: 50%; transform: translateX(-50%); bottom: 16px; width: min(560px, 100% - 48px); border: 1px solid var(--border-strong); border-radius: var(--r-md)`.
- Layout: `grid-template-columns: 72px 1fr 44px; gap: 12px; padding: 8px 4px 8px 16px; align-items: center`.
  - **Note block:** the heard note at 24/700 `--text-1` ("D4", or "—" while listening), and cents below at 13/600 tabular ("−3 ¢").
  - **Middle:** a status line at 13/500 ("Target D4 · in tune", "D4 is 12 ¢ flat", "Hearing E4, looking for D4", "Listening…"), with Hz right-aligned at 12 tabular `--text-3`. Under it, the meter: an 8px track (`--surface-3`, radius full); an in-tune band ±10 ¢ (20% of the width, centred, `--success-soft`); a centre tick 2×16px `--text-3`; and the needle, 4×20px, radius full, at `left: 50% + cents%` clamped to ±50, transitioning `left` over 80ms (none with reduced motion).
  - **Close:** `.icon-btn` x (`tuner-toggle`).
- Colour by state: in tune (|¢| ≤ 10) → note, status and needle `--success`; near (10–50 ¢) → `--warning`; far or no target → needle `--text-1`, status `--text-2`; listening → note "—", no needle. Error → the whole middle shows the message in `--danger`, plus a "How to allow the microphone" link that opens the browser's help in a new tab.
- `aria-live="polite"` on the status line only. Throttle announcements to stable readings, not 20 a second.
- The existing logic (`tunerPanelInner`, `onTunerReading`, `tunerTarget`, in-place updates) stays; only the markup and classes change.

### 5.14 Fingering diagram card

`renderFingering` keeps its signature. These are the containers and CSS around it.

| Size | Container | Width | Height cap | Notes |
| --- | --- | --- | --- | --- |
| **Large** `.fg-stage` | card (`--surface-1`, radius `--r-md`, padding 16px) | `min(100%, 420px)`, centred | `40dvh` on Notes (sticky stage), `52dvh` in Practice; the SVG gets `max-height` and `width: auto` | Below the SVG: the **moves line** 17/600 `--text-1`, centred, min-height 24px. The words "Lift …" are wrapped in `--move-lift` and "Cover …" in `--move-cover` (split the existing `fingeringMoves().text`; if splitting is awkward, colour the whole line `--text-1`). On the right of the moves line, a 44px `hand` icon button when finger labels are on. Tapping the SVG plays the note (`oc-play-selected`, unchanged) |
| **Medium** `.fg-cell` | button cell, bg `--surface-1`, 1px `--border`, radius `--r-sm`, padding 6px | grid column ≥104px on phone (3 columns at 360), ≥132px desktop | none | Selected: 2px `--selected-bg` border (inset with `box-shadow`, so the layout doesn't jump). Hover: border `--border-strong`. Dimmed by the scale filter: opacity 0.35 (keeps the tap). Focus ring. `aria-pressed` on the selected one |
| **Mini** `.fg-mini` | no background | 64px (arpeggio), 72px (Practice "up next"), 48px (row leading slot) | — | Between minis in an arpeggio: `.fg-move` 56px wide, 12/500 `--text-2`, centred, up to 3 lines, with a 16px chevron-right `--text-3` above it |

SVG classes in `styles.css` get new values only:

- `.fg-body`: fill `--surface-0`, stroke `--border-strong`.
- `.fg-c` (covered): fill and stroke `--hole-covered`.
- `.fg-o` (open): fill `--hole-open`, stroke `--hole-covered`, 2px.
- `.fg-mouth.fg-blow` and `.fg-blow-label`: `--accent` (the "do this now" mark keeps the brand red).
- `.fg-changed`: stroke `--accent`, 4px.
- Arrows: `.fg-arrow-up` `--move-lift`, `.fg-arrow-down` `--move-cover`.
- `.fg-dim`: 0.3.
- `.fg-note`: `--text-1`.
- `.fg-size` and `.fg-strip-label`: `--text-3`. In SVG units these render at least 12px at the large size; in mini/medium, sizes and labels are hidden (already the case unless `showSizes` is on).

Legend line `.fg-legend` (first time only): a row of three 16px glyphs with labels 13 `--text-2` and a "Got it" ghost `.btn-sm` (`oc-legend-dismiss`), placed directly under the stage.

---

### 5.15 The pan, drum and kalimba picture (`js/pan.js`)

Every note of the picture is a button: `role="button"`, `tabindex="0"` and an `aria-label` with its name ("D3"; "Empty place" for a free slot), given by `renderPan` itself, so every screen that shows the picture gets it, and the website's demo too. Enter or Space is the same as a tap (one `keydown` handler in `js/app/main.js` turns the key into the click; the website's demo has its own). Focus shows as a ring on the note's own shape in `--focus` (`css/pan-drawing.css`), and stays on the note across a re-render. A new picture (another instrument drawn by `pan.js`) uses `panNoteA11y` the same way.

## 6. Screen-by-screen redesign

The wireframes are at 360px. `[ ]` is a button, `( )` a chip or segment, `▾` a select, `›` navigation, `⋯` a menu, and 🎤 means the `mic` icon (not the emoji).

### 6.1 Wizard: families (phone-01, desktop-01)

```
┌──────────────────────────────────────┐
│ Welcome                              │ app bar, no back on first run; "← Add instrument" otherwise
├──────────────────────────────────────┤
│ Step 1 of 3                          │ 13 text-3 (count = 1 + ticked families, updates live)
│ Which instruments do you play?       │ 24/600
│ Pick all that apply. You can add     │ 15 text-2
│ more later.                          │
│ ┌──────────────────────────────────┐ │
│ │ ◎  Handpan                    ☐ │ │ selectable tile = .row in a .list, 72px,
│ │    Pick yours by scale           │ │ trailing 24px checkbox; selected: selected-bg check,
│ ├──────────────────────────────────┤ │ row bg surface-2
│ │ ⬭  Ocarina                    ☐ │ │
│ │    Bought, or one you're making  │ │
│ ├──────────────────────────────────┤ │
│ │ ━  Flute                 SOON    │ │ disabled row, badge "Soon"
│ └──────────────────────────────────┘ │
│                                      │
├──────────────────────────────────────┤ sticky bottom action bar (wizard only):
│ [Just browse scales]        [Next →] │ ghost left (first run only) · primary right, btn-lg
└──────────────────────────────────────┘
```

- When nothing is ticked, Next stays disabled with the helper "Tick at least one" shown above the bar.
- The wizard action bar (`.actionbar`): fixed bottom, bg `--bg`, top border, padding 12px 16px + the safe area, and `justify-content: space-between`. The content gets matching bottom padding.
- Desktop: the content is centred at `--reading-max` (640px), and the action bar is inline at the end of the content (static, not fixed).

### 6.2 Wizard: which handpan (phone-02, desktop-02)

```
App bar: ← | Add instrument            (or "Welcome")
Step 2 of 3 · Which handpan do you have?
┌ sticky under app bar ───────────────┐
│ [⌕ Search scales…               ]   │ .input 48px
│ (All) (9 notes) (10) (11+)          │ chips-scroll; same filter as Try a scale
└─────────────────────────────────────┘
KURD                                    overline group headers (by family, in SCALES order)
│ D Kurd                            › │ .row 64px: title; meta "9 notes · D3 ding";
│ 9 notes · D3 ding                   │ the description is left out here (it's in Try a scale)
│ E Kurd …                            │
CELTIC MINOR
│ …                                   │
Custom layout? Add it later from        13 text-3, at the end of the list
"Try another scale" → Pan → Customize.
Action bar: [Skip]
```

- Tapping a row adds the handpan (`wizard-pick-handpan`) and moves to the next step. The "D Kurd added" toast shows only once the wizard ends, on Home, and in the meantime the step title confirms it ("D Kurd added. Now your ocarina.").
- Desktop: rows become a 3-column card grid (`.grid-cards`, `minmax(260px, 1fr)`), with search and chips sticky.

### 6.3 Wizard: add an ocarina (phone-03, desktop-03) and "I have one"

```
Step 3 of 3 · Add an ocarina
┌ .list ──────────────────────────────┐
│ ⬭  I have one                     › │ 80px rows, meta 13 text-3 (2 lines)
│    A bought ocarina. You'll chart   │
│    it with the tuner.               │
├─────────────────────────────────────┤
│ ⚒  I'm making one                 › │
│    A clay ocarina tuned to a        │
│    handpan scale.                   │
└─────────────────────────────────────┘
Action bar: [Back]                [Skip]
```

"I have one" form (the same pattern as the flute step):

```
Your ocarina
Name        [ My ocarina                 ]
Type        [ Unknown or other: chart it… ▾ ]
— when a chart is chosen —
Key         [ Alto C                     ▾ ]
            Chart source: maker.com          13 text-3 link
— when custom —
Holes, thumb holes included   [−] 12 [+]     stepper-num (4–13), replaces the select
            Its chart is worked out from the instrument: you blow it into the tuner…
Action bar: [Back]            [Add ocarina]
```

### 6.4 Wizard: design an ocarina (phone-04, desktop-04)

The note-window pills and the note chips show the same choice twice, so they merge into one **note strip** with a movable window.

```
Design an ocarina
Handpan scale   [ F Low Pygmy (17)             ▾ ]
┌ row ────────────────────────────────┐
│ Transpose  [−]  0  [+]   semitones  │ stepper-num (−6…+6)
│ Gu notes                    [■━━ ]  │ switch (only when the scale has gu notes)
└─────────────────────────────────────┘
Chambers
The full scale needs 3 chambers.        15 text-2
( 1 )( 2 )( 3 )                         seg; selected = selected-bg
— only when fewer chambers than needed —
Which notes? One chamber holds 9.       15 text-2
 G#2 A#2 C3 C#3 D#3 [F3 F#3 G#3 A#3 C4 C#4 D#4 F4 F#4] G#4 A#4 C5
                                        all notes as chips; the chosen window is selected
                                        (selected-bg); notes outside it are .is-static
[‹ Lower]  (Start on the ding)  [Higher ›]
                                        icon+label secondary buttons step to the previous/next
                                        window (wizard-oc-window with that window's start);
                                        the ding chip is a toggle-style chip, selected when the
                                        window starts on the ding
9 notes · 8 holes · 1 chamber           13 text-3 summary
Name            [ F Low Pygmy (17) ocarina ]
Action bar: [Back]          [Start building]
```

Desktop: a two-column card, form fields on the left and a medium fingering preview of the all-closed note on the right (the same preview as Build › Design).

### 6.5 Home: My instruments (phone-05, desktop-05)

```
┌──────────────────────────────────────┐
│ My instruments             🎤   ⚙    │ app bar
├──────────────────────────────────────┤
│ ┌ .list ────────────────────────────┐│
│ │[⬭] Blue D Kurd                 ⋯ ││ .row: glyph tile, title, meta "Ocarina · 9 notes ·
│ │    Ocarina · 9 notes · 2 chambers ││ 2 chambers"; whole row opens; ⋯ = 44px menu
│ ├───────────────────────────────────┤│
│ │[⬭] F Low Pygmy (17) ocarina    ⋯ ││
│ │    BUILDING 1/7 · Design · 9 notes││ warning badge + meta
│ ├───────────────────────────────────┤│
│ │[◎] D Kurd                      ⋯ ││
│ │    Handpan · 9 notes              ││
│ └───────────────────────────────────┘│
│ [ + Add instrument               ]   │ btn-secondary btn-block
│ ┌───────────────────────────────────┐│
│ │[⌕] Try another scale            › ││ .row: "Browse every scale without saving"
│ └───────────────────────────────────┘│
│ PLAYLISTS                            │ .list-title
│ ┌───────────────────────────────────┐│
│ │[≡] Favorites                 ▶  › ││ meta "7 chords · 2 instruments"; ▶ = open-playlist-chords
│ └───────────────────────────────────┘│
│ ┌ tip card (signed out & has data) ─┐│
│ │ Sync across devices      [Set up] ││ 13; Set up → #settings (Sync); dismissible ×
│ └───────────────────────────────────┘│
└──────────────────────────────────────┘
```

- Row ⋯ menu: **Edit instrument**, **Share…**, **Remove** (danger → confirm sheet), the same for every instrument. The corner × goes. A shared handpan, tongue drum or kalimba carries a copy of its notes (`layout`, refreshed each time it is shared) and opens from its code as a visiting instrument on its own screens (`openSharedLayout`).
- Add instrument is a secondary button, not red: it's the action you take once. (A red button on a screen you visit daily trains people to ignore red.) When the list is empty, the empty state shows Add instrument as a primary `btn-lg`.
- No tab bar on Home. The tuner works here with no target (it shows the nearest note).
- Desktop: two columns within `--content-max`, instruments `2fr` and Playlists `1fr`. The instrument list becomes a grid of row-cards `minmax(320px, 1fr)`.

### 6.6 Try a scale: the catalogue (phone-06, desktop-06)

```
App bar: ← | Try a scale        🎤
Sticky: [⌕ Search scales by name or family…]   (All)(9 notes)(10)(11+)
KURD
│ D Kurd                                   › │ .row 72px: title; meta "9 notes · D3 ding";
│ 9 notes · D3 ding                          │ 3rd line: description, 1 line clamp, text-3
│ The most popular handpan scale worldwide…  │
…
```

- Removed from this screen: sync bar (moved to Settings), My layouts (duplicate of Home), playlists strip (on Home), ♭ Flats chip (moved to Settings).
- Tapping a row behaves as today (`select-scale` → unsaved instrument, Pan tab).
- Desktop: a card grid `repeat(auto-fill, minmax(260px, 1fr))` (4 columns in 1200px), keeping the family badge, name, meta and 3-line description. The search and chips row is sticky.

### 6.7 Handpan: Chords tab (phone-08, desktop-08). The daily screen.

Phone: the pan and the selected chord stay on screen while the chord list scrolls under them. This replaces today's 45dvh inner-scrolling list.

```
┌──────────────────────────────────────┐
│ D Kurd ▾                    ⑂   ⋯    │ app bar (⋯: Copy link to this chord, Settings, …)
├──────────────────────────────────────┤ ┐
│            ╭─────────╮           [⟳] │ │ sticky block, top: app bar
│           (  pan SVG  )              │ │ ⟳ = toggle-rotation, overlaid top-right
│            ╰─────────╯               │ │
│ ┌──────────────────────────────────┐ │ │ chord card: title 17/600, meta 13 text-3 (notes);
│ │ C Add9        [▶ Chord] 1× ▯  ⋯ │ │ │ ▶ Chord btn-primary; 1× speed; ▯ Add to a playlist
│ │ C4 · E4 · G4 · D3                │ │ │ (chordSaveBtn, a bookmark, filled when in one);
│ │ Goes well with (F)(G)(Am)        │ │ │ ⋯ More → sheet. One line of chips under it.
│ └──────────────────────────────────┘ │ │
├──────────────────────────────────────┤ ┘
│ ( All chords | Tap notes | Listen )  │ chordModeSegHtml
│ 6 main chords · Show all 61 [Filters·2]│ chordListLineHtml: count, scope, Filters
│ ┌──────────────────────────────────┐ │
│ │ C Dominant 9th                   │ │ chordRowHtml: name; "Dominant · 5 notes".
│ │ Dominant · 5 notes               │ │ No buttons in a row: a tap picks and plays.
│ │▌C Add9                         ▮ │ │ selected row: accent left bar; ▮ = in a playlist
│ │ …                                │ │
└──────────────────────────────────────┘
│ ♫ Chords  ♪ Songs  ≡ Playlists  ◎ Pan│ tab bar
```

**One thing at a time** (docs/navigation-redesign.md §3). The card answers "what is this chord, and what next"; everything set once or used rarely is one tap away:

- **The card has four controls**: ▶ Chord, the speed (1×), the bookmark, ⋯. The speed button is on every screen where something plays (chord cards, the song player, playlists), so a player can slow down to their level without leaving the screen; it is also in Settings.
- **Add to a playlist is a bookmark, not a heart**: it opens the Add to playlist sheet, it is not a one-tap favourite. It is on the card only. A row shows a small filled bookmark (`.chord-saved`, no button) when its chord is in a playlist.
- **⋯ is one sheet on every instrument** (`chordMoreSheet`): the instrument's rows, "Progressions with this chord" (the Goes well with sheet), then the instrument's extra content. Handpan (`hpMoreSheet`): Play the scale, Save this voicing, Copy link, related chords. Ocarina and flute (`ocChordMoreSheet`): octaves, blown-together pairs, the hole legend, Which finger is which.
- **The switch says what each way does**: All chords · Tap notes · Listen (`chordModeSegHtml`; was Browse · Identify · Listen). "Listen" keeps one meaning in the app: Oakhum names the chord of music playing around you.
- **The list head is one line** (`chordListLineHtml`): the count and "Show all" on the left, Filters (with how many are on) on the right.
- **Filters is one sheet on every instrument** (`chordFiltersSheet`): "Starts on" (the root chips, which used to be a row on the screen), Notes in chord, Type, then the instrument's field (ocarina, flute, recorder: Scale; a handpan has none). Clear all clears the root too, and the root counts in the button's number.

- **Selected-chord bar** with no chord selected: "Tap a chord to see it on the pan" (15 `--text-2`) plus a `[▶ Scale]` secondary button.
- **More sheet** (with a chord selected), as rows:
  - Play the scale (`play-scale`).
  - Save this voicing to "Favorites" (`update-playlist-entry`, only when it applies).
  - A **Related chords** section with the "Same type, other roots" and "Shares 2+ notes" chips (`select-chord`; tapping one closes the sheet and selects it).
  - Copy link to this chord.
- **Main chords first**: every Chords list opens on the instrument's main chords, the plain major and minor chords (`mainChordsInKey` in `js/chords.js`), from its home note up (a handpan's ding, an ocarina's or whistle's key note). An instrument with every semitone (more than 7 pitch classes) shows the six of the major key on its home note. The count line says "6 main chords · Show all 61"; "Main chords only" goes back (`chords-scope`, the `chordsAll` preference, synced). A filter, a root chip or a playlist shows every chord they match.
- **Goes well with** (`js/harmony.js`, on every instrument's chord card): the instrument's key is its home note, major or minor from its third. The chord's role in the key (I, vi, VII…) gives the chords that usually come next, as chips that select them, and "Progressions with this chord" in the ⋯ sheet opens a sheet of well-known progressions with this chord (Pop, Fifties, Epic, Folk…, by role). It only suggests chords the instrument can play. Each progression has ▶ (its chords one after another) and Save (a new progression; the toast's Open goes to it). A chord outside the key gets no line.
- **Filters sheet** (`chordFiltersSheet`): Starts on, as chips ("Any note", then the roots the chords have; `chords-root`); Notes in chord as count chips (2)(3)(4)(5+) (`chords-count`, multi-select); Type select (`chords-category`); then the instrument's own field. The footer has [Clear all] ghost and [Done] primary. The Filters button shows the number of active filters, the root included.
- **Now playing bar**: removed (26 Nov 2026). Playlists play from their own screen on every instrument; the Chords screen has no playlist filter or auto-play.
- **Identify mode:** the list area shows the hint "Tap notes on the pan to build a chord. Tap again to remove one.", the selected notes as static chips, [Clear], and the matches as `.row`s (name, category · notes, the bookmark `discover-bookmark`, ▶ `discover-play`). The custom combination row has the bookmark and ▶ as today. The sticky selected-chord bar hides in this mode.
- The Starts on chips use the display note naming from Settings.
- **Tablet (600–1023):** two columns, `grid-template-columns: 300px 1fr`. Left: the list section (its own sticky scroll area, `height: calc(100dvh - appbar - tabbar)`, `overflow: auto`). Right: the pan (max `min(100%, 60dvh)`), then the selected-chord card with Related chips inline (no More sheet).
- **Desktop (≥1024):** the same two columns with a 340px list. The right column is sticky and has the pan stage on top (max-height 64dvh) and, beneath it, the chord card at full width (title 20/600 on one line, notes, ♡, ▶ Chord, ▶ Scale, save-voicing, then Related chips inline). This fixes the cramped middle column in desktop-08.
- **Short landscape:** keep the existing 3-column rule.

### 6.8 Handpan: Pan tab (the layout editor, phone-07, desktop-07)

```
App bar: D Kurd ▾                 🎤  ⋯
[banner: Not saved · [Save]]           only for unsaved instruments
( Both shells | Top | Bottom )         seg (shell-mode)
       ╭───────────╮              [⟳]  pan stage, max min(100%, 55dvh); ⟳ overlay
      (  pan SVG    )
       ╰───────────╯
Tap a note to remove it · tap + to add  13 text-3, only for custom layouts
┌ card: Shells ───────────────────────┐
│ Name  [ My D Kurd               ]   │ only for custom layouts (custom-name-input)
│ TOP SHELL            [−]  8  [+]    │ stepper-num per shell
│ 9 notes incl. ding · 0 empty        │
│ BOTTOM SHELL         [−]  3  [+]    │
│ 0 notes · 3 empty                   │
└─────────────────────────────────────┘
[ Customize ]   [ Save ]                secondary (clone-layout, only when not custom) ·
                                        primary Save; when saved: "✓ Saved" as 13 success
                                        status text and the button becomes "Saved" disabled
Tab bar
```

- "Find Chords →" goes, because the Chords tab does that job.
- The Rotate pill moves to the pan overlay. The Flats pill moves to Settings.
- Desktop: two columns, as today: the pan left and a 320px side panel right (the Shells card and buttons).
- The note picker (`renderNotePicker`) becomes a sheet titled "Add a note". Its octave rows of note chips (40px) are kept, with in-use notes `.is-static`.

### 6.9 Playlists tab and a playlist's screen

**Current (26 Nov 2026).** A playlist is one kind of list (stored as a progression). The Playlists tab lists them with ▶ Play on every instrument (`progressionRowsHtml`, action `prog-play`); a row's › opens the playlist's screen (`viewProgression`, `#prog/<id>`), where Play runs it in time on the instrument on screen and a wind instrument also has "Practice chord by chord". The old playlist detail (`viewPlaylist`, `#pl/<id>`, Chords | Order, ocarina entry cards) and the handpan's playlist filter on Chords are removed; an old `#pl/<id>` link opens the playlist it was turned into.

**Adding and ordering (9 Dec 2026).** A playlist's chords are added on its own screen: **Add chords** (under the list, or in the empty state) opens a sheet of the instrument's chords, the main chords of the key first and "Show all" for the rest, as on Chords (`progAddSheet`). A tap puts the chord on the end and the sheet stays open, with the last chords and a ×n count on chords already in it, so a song goes in chord after chord. **New playlist** opens the new playlist with this sheet up. Each chord is one 56px row: drag handle (§5.5, Drag to reorder), the number and chord name over its notes (one line each, ellipsis), the bars stepper (34px-wide buttons on phones) and ⋯; the current chord has the row's accent bar and an accent number. The Chords | Order switch is gone. The bookmark on Chords still adds to any playlist. The sheet shows when the playlist is open on an instrument (a handpan, drum or kalimba on screen, or an ocarina, flute or recorder); otherwise the empty state offers the chord sheet only.

### 6.10 Ocarina: Notes tab (phone-10, desktop-10)

```
┌──────────────────────────────────────┐
│ Blue D Kurd ▾               🎤   ⋯   │
├──────────────────────────────────────┤
│ [ All notes                 ▾ ][▶ Scale]│ context row: scale filter select (flex 1, label
│                                      │ "Scale filter" visually hidden) + secondary button
│ ┌ .fg-stage (sticky, top: appbar) ──┐│
│ │            ▭ blow                 ││ large diagram, max-height 40dvh
│ │          ( ●  ●  ·  ● )           ││
│ │          (  ○  ●  ·   )           ││
│ │                D3                 ││
│ │      Lift R3 and R2        [✋]   ││ moves line (17/600, lift/cover coloured);
│ └───────────────────────────────────┘│ hand icon only when finger labels are on
│ ● covered ○ open ◐ half    [Got it] │ legend, first time only
│ ┌────────┐┌────────┐┌────────┐       │ medium grid: 3 columns at 360
│ │  D3    ││  A3    ││  A#3   │       │ selected cell: 2px selected-bg border
│ └────────┘└────────┘└────────┘       │ dimmed: outside the scale filter
│ …                                    │
│ 9 notes · 2 chambers                 │ 13 text-3 (instrumentStatus)
├──────────────────────────────────────┤
│ ▦ Notes  ♫ Chords  ≡ Playlists  ⚒ Build│
└──────────────────────────────────────┘
```

- Removed from the toolbar: R4 L1 and mm (now Settings switches), ✋ Fingers (now the ⋯ menu, Settings and the hand icon on the stage), ♭ Flats (Settings), 🎤 Tuner (app bar).
- Tapping a medium cell selects it (`oc-select-note`). The sticky stage updates without scrolling, and tapping the stage plays the note.
- The stage's sticky height cap (40dvh) keeps at least two rows of the grid visible on an 844px phone.
- Desktop: `grid-template-columns: minmax(360px, 440px) 1fr; gap: 24px`. Left: the context row and stage, sticky. Right: the grid with `repeat(auto-fill, minmax(132px, 1fr))`. This uses the empty right half of desktop-10.

### 6.11 Ocarina: Chords tab (phone-11, desktop-11)

```
App bar: Blue D Kurd ▾            🎤  ⋯
[ All notes        ▾ ][ All types   ▾ ]   two selects, equal width (oc-scale-filter, oc-category)
61 chords · tap one for its fingerings    13 text-3
┌ .list ──────────────────────────────┐
│ C Dominant 9th   TOGETHER   ♡   ▶   │ .row 56: title; meta category; badge only when
│ Dominant                            │ a two-note pair exists; ♡ oc-show-playlist-picker;
├─────────────────────────────────────┤ ▶ oc-play-arp (icon-btn)
│ D Minor 9th      TOGETHER   ♥   ▶   │ expanded row (oc-chord-toggle): bg surface-2,
│ Extended                            │ accent left bar, content below:
│  Voicing  (D3)(A3)(C4)(E4)(F4)      │ chips; "Tap a note to move it to another octave"
│  ┌──────────────────────────────┐   │ arpeggio: .chips-scroll strip of 64px minis with
│  │ [D3] › lift R4 › [A3] › …    │   │ .fg-move labels between
│  └──────────────────────────────┘   │
│  TOGETHER  D3 + E4: blow both  [mini]│ pair rows: badge + text + 64px combined mini;
│                                     │ tap = oc-play-pair
├─────────────────────────────────────┤
│ …                                   │
└─────────────────────────────────────┘
▸ Not on this ocarina (14)              disclosure (<details>), closed by default; rows with
                                        "missing E5" meta, 0.7 opacity
```

- The "All chords ▾" playlist select and the "Practice" button move to the Playlists tab. 🎤 moves to the app bar.
- The "play together" badge becomes the neutral-accent `.badge-accent` "TOGETHER" (12px). The pair explanation sits in the expanded content.
- Only one chord is expanded at a time (as today).
- Desktop: master-detail, `grid-template-columns: 360px 1fr`. Left: the filters and list, with the selected row highlighted but not expanded. Right (sticky): the selected chord's detail at larger size: title 20/600, ♡, ▶ Play arpeggio, voicing chips, then the arpeggio as **medium** diagrams (`size: 'medium'`) with move labels between and wrapping, then the pairs.

### 6.12 Practice (phone-12, desktop-12)

A full-screen focus view. There's no tab bar, and the app bar is simplified.

```
┌──────────────────────────────────────┐
│ ✕   Practice · Favorites       🎤    │ ✕ = oc-practice-stop; 🎤 = tuner (drives auto-advance)
├──────────────────────────────────────┤
│ D Minor                              │ 20/600
│ Chord 1 of 3 · note 2 of 3           │ 13 text-3
│ ━━━━━━━━━━━━━━━━━░░░░░░░░░░░░░░░░░░  │ 4px progress bar over all steps (text-1 on surface-3)
│ ┌ .fg-stage ────────────────────────┐│
│ │        large diagram, max 52dvh   ││ tap = oc-practice-next (unchanged)
│ │           with arrows             ││
│ │               D3                  ││
│ │        Next: lift R4              ││ 20/600; lift/cover coloured
│ └───────────────────────────────────┘│
│ [mini A3]  Up next: A3               │ 72px mini + 15 text-2 (+ next chord name when it
│                                      │ changes)
│ Listening for D3 · play the note     │ 13 text-3 when the tuner is on; otherwise
│                                      │ "Tap the diagram or Next to move on"
├──────────────────────────────────────┤
│ [ ‹ Back ]          [ Next › ]       │ bottom action bar: secondary 1fr, primary 2fr, btn-lg
└──────────────────────────────────────┘
(tuner strip docks above the action bar when on)
```

Desktop: a centred column at `--reading-max` with the same order. The stage gets 60dvh.

### 6.13 Build tab: shared frame (phone-13…15, desktop-13…15)

```
App bar: Blue D Kurd ▾            🎤  ⋯
(1)━(2)━(3)━(4)━(5)━(6)━(7)            .bsteps
Step 3 of 7
Voice and drill  leather-hard          20/600 + text-3 qualifier
…step content…
[ Next: Bone-dry check ]  primary, btn-block on phone, at the end of the content (not sticky,
                          because the tab bar and tuner are already docked at the bottom)
[ Unglazed: finish now ]  ghost, bisque step only
Tab bar
```

- The "🎤 Tuner · Design, step 1 of 7 · 9 notes · 2 chambers" toolbar goes. The tuner is in the app bar, the step is in the stepper, and the notes and chambers summary moves to the Design step.
- With 2 or more chambers, the leather, bone-dry, bisque and final steps show a **chamber switch** `( Chamber 1 · D3 | Chamber 2 · E4 )` (seg) under the title, so only one chamber's checklist is on screen. The choice is view state only (`state.oc.buildChamber`, default 0). It moves to the next chamber by itself once every hole and reading in the current one is filled.
- Desktop: the content sits at `--reading-max` on the left, and a **sticky preview panel** on the right (`grid-template-columns: minmax(0, 640px) 1fr`) shows the chamber's medium fingering diagram with hole sizes (as a drilling map, `showSizes: true`), plus the step's summary (volume and ball on Body; holes done n/m on leather).

### 6.14 Build › Design (phone-13, desktop-13)

```
┌ card ───────────────────────────────┐
│ Handpan scale  [ D Kurd         ▾ ] │
│ Transpose      [−]  0  [+]          │
│ Gu notes                    [switch]│
│ Chambers  The full scale needs 2.   │
│ ( 1 | 2 )                           │
│ Which notes?  (note strip + ‹ ›,    │ the same component as §6.4, only when fewer chambers
│               start on the ding)    │
│ Notes — tap one to leave it out     │ chips: in = selected, out = .is-off
│ (D3)(A3)(A#3)(C4)(D4)(E4)(F4)(G4)(A4)│
│ Chamber 1: D3 A3 A#3 C4 D4 · 4 holes│ 13 text-3
│ Chamber 2: E4 F4 G4 A4 · 3 holes    │
│ [medium preview diagram]            │ phone only (desktop: right panel)
└─────────────────────────────────────┘
▸ Start from an earlier build          <details>; select inside (b-from), shown only when
                                       earlier builds exist
```

### 6.15 Build › Body (phone-14, desktop-14)

```
┌ card ───────────────────────────────┐
│ Clay body  [ Generic clay · 11%  ▾ ]│ includes "Add a clay body…" (unchanged); helper:
│            learned from 2 builds    │ "Manage clay bodies in Settings"
│ ▸ Advanced                          │ <details>: Shrinkage for this build [11.0] %
└─────────────────────────────────────┘
CHAMBER 1 · CLOSED NOTE D3              overline (per chamber card, or the chamber switch
┌ card ───────────────────────────────┐ when ≥2 chambers; Body shows both stacked, since they're
│ Window shape                        │ short)
│ ( ▭ Rectangle | ◯ Round | ⬭ Oval )  │ seg with shape icons
│ Width [13 mm] Length [9.75 mm]      │ three .input-unit fields in a 3-column grid
│ Wall [4 mm]                         │ (2 columns when round)
│ ┌ result ─────────────────────────┐ │ surface-0 inset block:
│ │ Inside volume       1635 ml     │ │ label 13 text-3 / value 17/700 text-1, tabular
│ │ Form around a ball   146 mm     │ │
│ │ After firing        ~1153 ml    │ │
│ └─────────────────────────────────┘ │
│ A starting point: the finished pitch can land a couple of semitones away…  13 text-3
└─────────────────────────────────────┘
```

### 6.16 Build › Voice and drill (phone-15, desktop-15)

```
( Chamber 1 · D3 | Chamber 2 · E4 )
┌ card: 1 · Closed pitch ─────────────┐
│ Cover all holes and blow.           │
│ Target D3 · 130.7 Hz                │ 15 text-1 / tabular
│ [ 130.5          Hz ][🎤]           │ .rec
│ ✓ Closed note in tune               │ .rec-status success
│ last build 131.2                    │ 13 text-3, when starting from an earlier build
└─────────────────────────────────────┘
┌ card: 2 · Test hole ────────────────┐
│ Drill a test hole where R4 goes.    │
│ Diameter [ 6        mm ]            │
│ Blow with only that hole open:      │
│ [ 146            Hz ][🎤]           │
└─────────────────────────────────────┘
┌ card: 3 · Drill the holes  2/4 ─────┐ count of done holes
│ In this order. Sizes are at         │
│ leather-hard; targets are 11.0%     │
│ lower for shrinkage.                │
│ ☑ R4  3 × 9.9 mm   YOUR TEST HOLE   │ hole row: 44px checkbox (b-hole-done), finger 15/700,
│   A3 → 195.8 Hz                     │ size 15; badge; line 2: target 13 text-3;
│   [ 194          Hz ][🎤]           │ line 3: .rec; line 4: .rec-status
│   A3 is 16 cents flat: open it      │
│   slightly                          │ done rows: title text-3, the .rec stays editable
│ ☐ R3  6.6 mm                        │
│   A#3 → 207.4 Hz                    │
│   [               Hz ][🎤]          │
└─────────────────────────────────────┘
(before readings exist: "Record the closed pitch and the test-hole pitch to see every hole's
size." as an .empty-style note inside card 3)
[ Next: Bone-dry check ]
```

**Bone-dry, bisque and final** use the same frame: the intro paragraph (15 `--text-2`), then per chamber one card listing every note as a row (note 15/700 + target Hz 13 `--text-3`, then `.rec`, then the status, plus "rose +18 ¢ since leather-hard" and "last build …" as 13 `--text-3`). Next/Finish at the end. Bisque adds [Unglazed: finish now] as ghost.

**Done:** a card with the success title "Blue D Kurd is finished" (20/600), the body text, a learned-shrinkage result block (the same inset style as Body), and per-chamber hole sizes as a two-column table (finger | size). Below it, two buttons: [Open Notes] (primary, switches tab) and [Share…] (secondary).

### 6.17 Set up a bought ocarina (phone-16, desktop-16)

The current screen is two long forms. The new one is a guided capture with the finger assignments folded away.

```
App bar: Market ocarina ▾          🎤  ⋯
Set up                                  20/600
Blow each line into the tuner. Tap 🎤,  15 text-2 (one sentence, plus "Blow steadily at a
blow, and it fills itself in.           medium breath." as 13 text-3)
┌ card: Holes and fingers ────────────┐
│ 12 holes · standard order     [Edit]│ summary: "R4 R3 R2 R1 L4 L3 L2 L1 LT RT + 2 sub-holes"
│ R4 R3 R2 R1 L4 L3 L2 L1 LT RT R4 L4 │ 13 text-3; Edit opens the "Hole fingers" sheet:
└─────────────────────────────────────┘ a 2-column grid of "Hole n [finger ▾]" (s-finger)
┌ card: Readings   5 of 13 ───────────┐ count, plus a 4px progress bar
│ All holes closed                    │ .row-like blocks, each: label 15/600,
│ [ 293.2          Hz ][🎤]  ✓        │ .rec, ✓ when filled
│▌Only hole 1 open · R4    ← next     │ next unfilled row: accent left bar + "Next" badge,
│ [                Hz ][🎤]           │ scrolled into view; when the tuner captures into a
│ Only hole 2 open · R3               │ row, the next empty row arms by itself
│ …                                   │
└─────────────────────────────────────┘
[ Work out the fingering chart ]        primary block, disabled until all 13 are filled; the
5 readings to go                        13 text-3 helper says how many remain
Current chart: 21 notes. Predictions…   13 text-3, when calibrated
```

**Auto-advance:** when a reading is captured through the record field on this screen, the next empty reading arms by itself (the tuner stays on). Rows can still be typed or re-recorded in any order.

### 6.18 Tuner strip (phone-17, desktop-17)

Spec in §5.13. On this screen, the docked strip sits above the tab bar, the readings card scrolls freely above it, and the armed row is never covered. Compared with the current panel, the heard note and cents get their own large block, the in-tune band is visible, and closing is a 44px button.

### 6.19 Settings (new)

```
App bar: ← | Settings
NOTES AND DISPLAY
│ Theme        ( Dark | Light | Auto )│ rows: label 15/600 left, control right; at <400px
│ Note names   ( Auto | C# | D♭ )     │ the control drops below the label (row grid wraps)
│ Note style   ( C D E | Do Re Mi )   │
PLAYING
│ Speed                [slider, presets]│
│ Seconds per chord in auto-play [−] 4 s [+]│
HANDPANS AND DRUMS                        only for someone who has or is trying one
│ Ring orientation  ( Standard | Rotated ) │
OCARINAS AND FLUTES                       only for someone who has or is trying one
│ Finger labels in holes            [sw] │
│ Hole sizes in mm                  [sw] │ builders, or anyone who has it on
│ Close-up of flute holes           [sw] │
│ Which finger is which               › │
│ Show the diagram legend again          │
BUILDING                                  builders only (canBuild)
│ Clay bodies                          › │
│ Microphone readings                  › │ what Listen hears (was "Listen debug")
ACCOUNT AND ABOUT
│ Sign in / account · Privacy notice · Send feedback · Check for updates · logo │
```

**Four sections for most people** (docs/navigation-redesign.md §6). A family's rows show only to someone who plays that family (`settingsFamilies`: the instruments in My instruments and the one open now), so a handpan player does not scroll past fingering-diagram switches.

**Note names: Auto** (the default). Each instrument is written the way its scale is written, so that no letter repeats (`preferFlats` in `js/data.js`): a D Kurd shows B♭, a D major whistle F#. When that is a tie (every semitone, or no black keys) the home note decides. `state.useFlats` is read everywhere as before; it is now computed from the `noteNames` preference ('auto', 'sharps', 'flats') and the instrument on screen. A stored D♭ choice stays; a stored C# was also the old default, so it becomes Auto.


Turning on finger labels for the first time opens the "Which finger is which" sheet once (existing `handLegendSeen` behaviour).

### 6.20 Sheets used across screens

- **Add to playlist** (`renderPlaylistPicker`): title "Add to playlist", a `.list` of rows (24px check in the leading slot, name, count trailing), then a "New playlist" row that turns into an input + Create.
- **Share** (`shareModalHtml`): title "Share this instrument". The explanation (15 `--text-2`), the code at 32/700 with letter-spacing 0.18em, the QR on a white 240px block, the link in a read-only `.input`, and a footer with [Copy link] primary and [Close] ghost.
- **Which finger is which** (`handLegendModal`): title, sub-line, `renderHandLegend()` at full width, and [Close] in the footer.
- **Help** (`helpSheet`, one for every screen and instrument): opened by `data-action="help-open"`. With `data-id` it shows that article (`help/en/<id>.md`, drawn by `helpHtml` in `js/helpdoc.js` inside `.help-doc`); with an empty `data-id` the list of articles by section, as `.list` rows; with no `data-id` the article for the current screen (`helpScreenKey` → `HELP_SCREENS` in `js/features.js`). Footer: [All help topics] ghost and [Open on oakhum.com] secondary. Entry points: a "?" (`uiHelp(id, anchor)`, a 24px round icon with a 44px tap area, `--text-3`, next to a heading, control or in a sheet's head through `uiSheet({ help })`) at each relevant point; Settings › Account and about › Help; and the Help row ("About this screen") in every ⋯ menu. A new screen gets its key in `helpScreenKey`, never its own help UI. `docs/help-centre.md`.
- **Shared instrument banner:** `.banner` with "Shared instrument K7Q2XD · read-only" and [Add to My instruments].

---

## 7. Implementation order

Each step is one small commit that can be checked on the Vercel preview at 360px, 390px and 1280px before the next. Run `node --test` and `python3 build.py` before each commit, as `CLAUDE.md` requires. No step changes handpan behaviour, and steps 1–4 shouldn't change any layout.

1. **Tokens.** Replace `:root` with §4, including the legacy aliases. Add `data-theme="dark"` on `<html>` in the HTML template. *Check:* the screens look the same except for lighter muted text, and nothing turns unstyled. Grep for hard-coded hex values in `styles.css` (for example `.share-qr #fff`, `--error,#e05`) and swap them for tokens.
2. **Base type and focus.** Body 15px, the minimum-12px sweep (`.family-badge`, `.editor-section-title`, `.b-step`, `.oc-arp-move`, `.fg-strip-label` and other 9–11px rules), the global `:focus-visible` ring, tabular numerals for Hz and counts. *Check:* no text under 12px in the computed styles on any screen.
3. **Icons.** Add the icons from §5.1 to `js/icons.js`, and replace the 🎤 and ✋ emoji.
4. **Primitives CSS:** `.btn` sizes and variants, `.icon-btn`, `.chip`/`.chips`/`.chips-scroll`, `.seg`, `.switch`, `.field`/`.input`/`.select`/`.input-unit`, `.stepper-num`, `.card`, `.list`/`.row`, `.badge`, `.empty`. Then the `ui*` helpers in `app.js`. *Check:* a temporary `#kitchen-sink` hash renders every component in both themes. Remove it before the PR.
5. **App bar.** `uiAppBar()` replaces every `.app-header`/`.breadcrumb`, with the back logic from §3 and the switcher. *Check:* the playlist screen's back goes where you came from, and every former breadcrumb target is reachable.
6. **Tab bar.** `uiTabBar()` with the handpan Chords/Pan tabs (mapped to the `chords`/`editor` views) and the ocarina tabs (`state.oc.tab`). Add `#i/<id>/<tab>` for ocarina. Remove "Find Chords" and "← D Kurd". *Check:* the handpan `#scale=`/`#custom?` deep links still open, and there's no horizontal scroll at 360px.
7. **Sheet component.** Migrate the playlist picker, note picker, share and hand legend to it, then add the ⋯ menu (popover on ≥600) and the confirm sheet (replacing `confirm()`). *Check:* Esc, the scrim, focus return and body scroll lock.
8. **Settings screen** (`#settings`). Move flats, solfège, ring orientation, autoplay seconds, finger labels, hole sizes, the legend reset and sync into it. Add the theme pref and the light/auto CSS. Remove those toggles from all toolbars (Rotate stays as the pan overlay). *Check:* every pref still persists through `savePrefs`, and the light theme reads correctly in daylight (the pan stays dark).
9. **Toast** restyle, positioning and clearing on view change.
10. **Tuner strip and record field.** Dock the panel (§5.13), add the body padding classes, the app-bar mic, and `uiHzField` with the arm-and-capture behaviour (§5.3). *Check:* on Set up, the armed row is never covered, recording works with the tuner off, and practice auto-advance still works.
11. **Home, Try a scale, wizard** (§6.1–6.6). Remove the sync bar, My layouts and the duplicate playlists strip. Add the wizard action bar and the merged note strip. *Check:* first run, Add instrument, Skip and "Just browse scales" all work.
12. **Handpan Chords and Pan** (§6.7–6.8): the sticky pan and selected-chord bar on phone, the Filters, More and Now playing bars, the Identify segment, and the two-column desktop layout. *Check against the old build, side by side:* the same chord list order and counts for every filter combination, discover results, autoplay timing and saving voicings.
13. **Playlists tab and playlist detail** (§6.9), including Practice start and the ocarina playlist-entry cards. Remove the ocarina playlist select from Chords.
14. **Ocarina Notes, Chords and Practice** (§6.10–6.12): the sticky stage, medium grid, master-detail Chords on desktop, and the Practice focus view.
15. **Build and Set up** (§6.13–6.17): the stepper, chamber switch, card structure, desktop preview panel, Set up guided capture and hole-fingers sheet, and the Clay bodies page in Settings. **A4:** deferred by the owner's decision. There is no A4 setting for now: the reference stays 440 Hz everywhere (tuner, builder targets and `build.a4` of new builds).
16. **Final pass:** at 360px every screen in both themes, no horizontal scroll (`document.documentElement.scrollWidth === innerWidth`), every interactive element ≥44px (spot-check with devtools), `aria-label` on every icon button, keyboard-only navigation through the tabs, sheets and wizard, and reduced motion. Retake the 34 screenshots for the PR description.

### Instrument photo, editing and hole layout (bought ocarinas)

- **One place per instrument.** An ocarina or flute you set up yourself (`kind: 'custom'`) is edited on its **Set up** tab: a "Your ocarina" card at the top (Name, Photo, number of holes; `instFieldsHtml`), then Where the holes are, Holes and fingers (with Reverse right/left hand) and Readings. ⋯ › Edit instrument opens that tab. Ocarinas and flutes without a Set up tab (published chart, designed here) use the **Edit instrument** sheet (`instEditSheet`): Name and Photo (Add / Change / Remove, a camera or library picture stored as a JPEG of at most 600 px). Changing the hole count clears the fingering chart; an ocarina keeps the fingers, single-hole readings and marked spots of the holes it still has (`withHoleCount` in js/builder.js).
- The photo is the instrument's avatar on Home (40 px, rounded).
- **Where the holes are** (Set up tab of a bought ocarina): a card with the photo and the marked holes, then the editor (`viewHoleMap`): the photo (or a plain shape), chips for each hole (number · finger, ✓ when marked, thumb holes "under"), the finger of the selected hole, Clear this spot, Done. Tapping the photo marks the selected hole and moves on to the next unmarked one.
- Each "Only hole N open" reading shows a small copy of the photo with that hole drawn open.
- Once every top hole is marked, the fingering diagrams draw the photo with the holes on it, sized from the calibration, thumb holes in the underside strip (`fgPhotoParts`).
- **Charted instruments get Set up too** (`viewChartSetup`): ocarinas and flutes from a published chart have the same tab without Readings: Your ocarina/flute (name, photo, key), Where the holes are (ocarinas), Holes and fingers, and Your fingerings (notes played your way). On Notes, "Not how you play it? Change the fingering" saves a fingering for that note (badge "Your fingering"); "Use the chart's one" puts the published one back. A key change moves fingerings set by hand with it and keeps renamed fingers.
- **Ocarina / flute Chords use the handpan Chords layout** (`viewOcarinaChords`, `ocChordStageHtml`): the same `.hp-chords` / `.hp-stage` / `.hp-card` / `.hp-list` structure. On top (sticky on phones; the right column from 600px): one fingering picture in place of the pan, then the chord card (title, notes, ♡, ▶ Chord, ⋯) with the notes in playing order as numbered buttons and the move for the note on show. Picking a chord in the list shows and plays it; while it plays, the picture, the lit note and the move step through the notes. ⋯ opens a sheet with the octaves, two-chamber pairs, the hole key and Which finger is which.

### Tongue drums: handpan screens, their own picture

A steel tongue drum is played like a handpan (struck notes, chords together, often a middle note), so it is a layout in the handpan engine and uses the handpan screens unchanged: Chords, Drum (the Pan tab, renamed), Playlists, progressions, Listen, the setup, saving and links (`/tongue-drum/<slug>`, `/tongue-drum/custom`). Only these differ:

- **Picture:** `renderPan` draws a layout with `instrument: 'tongue-drum'` as tongues: each note a rounded `rect` (coloured by `css/pan-drawing.css` like a dent) inside a U-shaped cut, pointing at the middle; the lowest at the bottom, the others climbing alternately right and left as makers lay them out; `centre: true` puts the lowest note in the middle as a round tongue. Same note ids and classes, so taps, chord colours, the playing glow and the editor need nothing new.
- **Drum tab:** one **Tongues** count instead of the two shells, no shell switch and no ring rotation, and a "Lowest note in the middle" switch on every drum: many drums sold with a catalogue tuning have no middle tongue. A catalogue drum drawn the other way round from the maker's keeps it in its link (`?centre=0` or `?centre=1`) and in what is saved.
- **Sound:** its own struck voice (`'tongue-drum'` in `js/audio.js`), purer than the handpan's.
- **Data:** `js/tonguedrums.js`, each tuning with the maker's listing as its source.

### Kalimbas: the same screens, a row of keys

A kalimba is the third layout family. What differs between handpans, tongue drums and kalimbas lives in one registry, `LAYOUT_FAMILIES` in `js/layoutfamilies.js`: each family's tunings, its word ("kalimba"), the instrument tab's name (Pan, Drum, **Keys**), its most notes, its voice and the setup's words ("play the lowest note (the longest key, in the middle)", "then play each key"). The setup, Play list, editor, links (`/kalimba/<slug>`, `/kalimba/custom`), saving and the website read it, so a new family of this kind is one entry, its data file and its picture.

- **Picture:** `renderPan` draws a layout with `instrument: 'kalimba'` as a board with a sound hole and a bridge; each note a key (`rect.pan-note.kalimba-key`), longer the lower it is, labelled at its tip. Keys follow the tuning's `order` (left to right, as the maker's chart shows them) or the standard layout (`kalimbaOrder`: lowest in the middle, then alternately left and right).
- **Keys tab:** one **Keys** count (up to 21), no shells and no rotation.
- **Sound:** a plucked voice (`'kalimba'` in `js/audio.js`): a clear fundamental with a shorter ring than the drums and a quick bright pluck.
- **Data:** `js/kalimbas.js`, each tuning with its makers' charts as sources.

### Recorders: the flute's screens, their own picture

A recorder is a one-note instrument that plays from a published chart, so it is a chart family (`family: 'recorder'` in `js/charts.js`) and uses the ocarina and flute screens unchanged: Notes, Chords (arpeggios, the fingering of each note and what changes), Playlists, Listen, songs with the flute's tab, the setup, saving, links (`/recorder/soprano-baroque`). What is its own:

- **Data:** two charts, `recorder-baroque` (soprano, alto, tenor, sopranino) and `recorder-german` (soprano), each two octaves and a tone. Sources in the data file: the Woodwind Fingering Guide's basic chart, checked note by note against Yamaha's and Mollenhauer's charts. A size is a key of the chart with its own name and link slug (`instName`, `slug`).
- **Picture:** the flute's tube with a recorder's body (`fgFluteBody` style `'recorder'`: beak and window, head ring, flared foot), seven finger holes on top and the thumb hole in the "underside" strip under the first finger hole. A half-filled hole is the pinched thumb in the upper register, or one of the double holes open on the two lowest holes.
- **Setup:** "Which recorder do you have?" asks the fingering system (baroque, German, another: note by note), then "Do you know its key?" is its size (C: soprano or tenor; F: alto or sopranino).
- **Sound:** the `'recorder'` voice in `js/audio.js`: a clear, steady tone with a quick chiff and hardly any vibrato.
- **Shared with flutes:** `isTubeFamily` (drawn as a tube, holes counted from the mouthpiece down, a 3:1 photo) and `windWord` (the word in sentences) in `js/instruments.js`. A recorder without a chart (a German alto, a bass) is charted note by note like any other flute.

### Rule: one pattern per screen, for every instrument

Handpan, ocarina, flute and any instrument added later share their screens. Each screen is made of shared parts; an instrument supplies only what really differs (the picture of the instrument, its fingerings), never its own version of a screen.

| Screen | Shared parts | What an instrument supplies |
|---|---|---|
| Chords | `chordsScreenHtml` (picture + card on top, list below), `chordCardHtml` (▶ Chord, `chordSaveBtn`, ⋯), `chordRowHtml` (no buttons), the switch `chordModeSegHtml` (All chords · Tap notes · Listen), the list line `chordListLineHtml` (main chords / Show all, Filters), the Goes well with line and sheet (`goesWithLineHtml` / `goesWithSheet`, from `js/harmony.js`), the Filters sheet `chordFiltersSheet` (Starts on from `chordRootsOf`, `chordCountField`, `chordTypeField`) and the ⋯ sheet `chordMoreSheet`, the `.hp-chords` / `.hp-stage` / `.hp-card` / `.hp-list` CSS | its picture (pan drawing, fingering); its chord rows; anything below the card (ocarina/flute: notes in playing order and the move); its field in the Filters sheet (handpan: playlist; ocarina/flute: scale); its rows and extra content in the ⋯ sheet | One state for every instrument's Chords screen, `state.chordsUi` (`newChordsUi`: mode, filters, which sheet is open), and one set of actions (`chords-mode`, `chords-filters-*`, `chords-count`, `chords-root`, `chords-category`, `chords-more-*`), registered in `js/app/views/chords.js`.
| App bar and tab bar | `instrumentAppBar` (switcher, badge, banner), `instrumentTabs` / `instrumentTabBar` | its own tab (Pan, Drum, Kalimba or Notes; Build / Set up) |
| Playlists tab | `playlistsTabHtml` | nothing |
| Songs tab | `songsTabHtml` | nothing |
| A playlist's screen | `viewProgression`: its steps, Play in time on the instrument on screen | nothing (a wind instrument adds Practice chord by chord) |
| Progression | `viewProgression`: the player (picture, the step now, the Level segment, Play / Stop with a one-bar count-in), tempo, the steps. One timer (`progLevelTick`) for every instrument | its picture (the pan with strike numbers, or the fingering of the note being blown: `.prog-wind`) and its levels: Chord · Roots · Arpeggio · Groove (`strikePattern`), or on one-note instruments Roots · Arpeggio · Melody (`windPattern`) |
| Set up | the "Your …" card (`instFieldsHtml`), Holes and fingers, Where the holes are | what it needs set up (readings for a bought one) |
| Sheets, rows, fields | `uiSheet`, `uiRow`, `uiField`, `uiPicker`, `uiStepper`, `uiSeg` | content |

A change to a screen's pattern goes into the shared part, so every instrument gets it, and any older copy is deleted.

**Chords on a phone (≤599px).** Goal: at least three chords in view with the filters visible. The picture is capped (pan 25dvh, ocarina 23dvh, flute 15dvh) with no frame, the chord card is tighter (40px controls, 15px title, the notes in playing order on one scrolling line), the list head (the switch, then the count and Filters on one line) sticks right under the sticky stage (its height is kept in `--chords-stage-h` by `watchChordsStage`), chord rows are 50px, and the tab bar is 54px on phones.

**Holes are listed by finger.** A bought ocarina's holes are stored in opening order (the right little finger first; fingering choices rely on it), but every screen lists and names them by finger: R1–R4, L1–L4, thumbs, each sub-hole after its finger (`holeDisplayOrder`, `holeLabel`): "Only R1 open", chips "R1 ✓", Hole fingers rows with a small map of the hole when it is marked.

**Fit the photo.** Picking a photo opens a crop step (`photoCropSheet`): the photo under a frame of fixed shape (4:3 ocarina, 3:1 flute, `photoRatio`), drag to move, slider / pinch / wheel to zoom (`cropRect`). Rotate turns the photo a quarter turn clockwise (for an upright photo). Use photo saves the framed part (≤720 px wide); a new photo clears marked holes.

**Recording set-up readings in a row** (`recGuideHtml`): while one is armed, a guide bar sits on the tuner strip: "Step 3 of 6", "Now blow: Only R2 open" (with the hole marked on the photo when holes are marked), the reading just recorded ("✓ Only R1 open: D4 +37 ¢") and Stop. A capture buzzes the phone; the last one says "Every reading is in" in a toast.

**Listen (step 1).** On every instrument's Chords screen the same mode segment: **Browse / Identify / Listen** (Identify on an ocarina or flute: "Identify on every instrument" below). Listen uses the shared Chords parts: the instrument picture shows the chord heard (pan: lit notes, root colour on the root; ocarina/flute: the fingering of one of its notes), the card shows the chord (the root and "?" when unsure), a three-step confidence bar (Sure / Likely / Unsure), the second guess, the notes missing on this instrument and Stop; under it the chords heard so far as chips (solid sure, dashed unsure) with the overall confidence. Before the mic opens the card says in one sentence why and that nothing is recorded. Settings › Listen debug shows the live chroma, the chord guesses, pitch, level and threshold sliders. Action names use the `hear-` prefix (`listen-` belongs to Listen-for-a-scale).

**Links and Play (free to play, step 1; docs/free-to-play.md).** Every catalogue instrument has a path (`js/links.js`: `/handpan/d-kurd/chords/a-min`, `/ocarina/alto-c-12`, `/flute/tin-whistle-d`, `/handpan/custom?…`, `/s/CODE`), and the address bar always shows the link of what's on screen (`stateToHash` for handpans, `instUrl` for ocarinas and flutes; `#…` screens hang off `/`). A link opens the instrument as it is, not saved: handpans as before, ocarinas and flutes as a visiting instrument (`state.shared` with `link`). Every unsaved instrument shows the same **Not saved banner** (`notSavedBannerHtml`: "Not saved · try it, then keep it in My instruments" with Save) and the "Not saved" badge. **Play** (`viewPlay`) is where the app opens with nothing saved, and "Play something else" on My instruments: Handpan / Ocarina / Flute segment, Popular rows (each opens its link), then All scales / Your own notes, or Other keys and your own ocarina or flute (the wizard). An unknown link opens Play with "We couldn't find …" and the closest links. The tab title names the instrument, and on Vercel `middleware.js` gives each link its own preview card (`linkPreview`, images in `og/`).

### Add to home screen

A slim banner (`installBannerHtml`, the `.banner` style) on My instruments and Play something else, never on an instrument, never on the first-run screen, and only once the visitor has got something out of the app (a sound was played in this visit, or an instrument is saved): "Add Oakhum to your home screen: it opens like an app, full screen, and works offline." [Add] opens the browser's own install dialog where there is one (`beforeinstallprompt`, Android); elsewhere (iPhone) a sheet with the steps for that browser. Hidden in the installed app (`display-mode: standalone`) and for 30 days after ×.

### Page height

Screens sized to the window (the two-column Chords screen) use `--app-h`, the visible height kept up to date by `trackAppHeight()` (`visualViewport`), falling back to `100dvh`: some Android browsers with the address bar at the bottom report a `100dvh` that isn't what's on screen.

### The guided round (Play my notes)

On a handpan, tongue drum or kalimba, "Play my notes" first asks how many notes (`setup-count`, and for a tongue drum whether there's a round note in the middle), then shows the instrument with that many empty places and lights the one to play (`data-next`, pulsing). The order follows the drawing on screen (`setupGuideOrder`): the lowest note first, then round the drum clockwise from the bottom, a kalimba's keys left to right; places are numbered in that order. Each note heard fills the lit place; tapping a place makes it the one being played (a filled one is played again). A note already on another place is never dropped silently: "Heard F4: that's already tongue 3…". "Not sure · just listen" keeps the free listening. The notes keep their places in "Use the notes I played", and a tongue drum keeps the answer about its middle note.

On an ocarina or flute the guided round shows fingerings instead of lit places (`st.windGuide`). It always asks which type (ocarinas by their holes: 12, 6 and 4 have published charts (STL), 10 a generic one in two systems (said so in the row and on its chart); 7, 8, another number or made by hand don't yet, and the row says "no published chart found yet"; double and triple ocarinas get a line under the list with a link to ask for one; flutes: tin whistle in D (Woodwind Fingering Guide) or C (Clarke), a tin whistle in another key (no chart yet), Native American 6 or 5 holes, another flute). What is missing and why is listed in `CHART_GAPS` in `js/charts.js`. A type with a published chart gets the round below; one without a chart yet opens the add-instrument wizard's note-by-note setup with its holes filled in (`SETUP_WIND_TYPES`; a new chart is added there), then "Cover every hole and blow gently": that first note gives the chart and key (`windKeyFor`, any octave: a tin whistle sounds an octave above its chart). Then it shows the fingering of each next note of its own scale (major from the lowest note; a Native American flute's minor pentatonic), with arrows from the last one, and checks each note heard against it: "Heard A#4, expected B4. Check that the covered holes are fully closed…", "That's B4 again…". The notes done are chips above; tapping one plays it again. After seven notes it goes to Ready.

### Identify on every instrument

The Chords screen's segment is Browse | Identify | Listen on every instrument. On a handpan, tongue drum or kalimba the notes are tapped on the picture; on an ocarina or flute the picture is the instrument's notes as chips with the fingering of the last one tapped (`ocIdentifyParts`). The chords found come from the shared `identifyChord`; on an ocarina or flute one opens in Browse, where its fingerings, playlists and octaves are.

### Pendant ocarinas

An ocarina with up to four finger holes on top is drawn as a round pendant (`fgIsPendant`; thumb holes underneath don't count), its holes where the chart draws them when the chart gives positions (`px`, `py`) and sizes (`rel`), else by finger. The 6-hole English pendant is STL's chart (`ocarina-6-stl-c`, links `/ocarina/pendant-6-…`).

### Listening to real instruments

- **Pitch:** YIN, then checked against the spectrum (`refinePitch`): the strongest peak within a semitone of YIN's estimate, or no note when there is none. On a drum played without damping, the last note rings under the new one and YIN alone can settle between them (a phantom note). YIN can also read a whole number of periods too long when other tongues ring along (a B4 at 483 Hz read as 161 or 242 Hz, with nothing there): when the spectrum has nothing at YIN's estimate but a strong peak at 2–4 times it, that peak is the note. Low notes (YIN under 330 Hz) are checked on a longer window (`tunerFrame`, 8192 samples, about 170 ms): 85 ms can't separate two low notes a semitone or so apart (a handpan's Eb3 at 156 Hz with a 142 Hz note ringing on). And a handpan note's octave partial can outlast the note: when the note an octave down sounds too (a tenth of the power or more), that's the note.
- **Not on A = 440:** setting up by ear names notes on the instrument's own tuning (`tuningOffsetCents`: the offset most notes agree on, from three notes; one badly tuned note doesn't move it). A drum in 432 Hz sits about 32 cents low; its lowest tongue, struck a little lower still, read as the semitone below. The result says "Tuned to A = 432 Hz". Setting notes one at a time in the editor ("Play it") does the same once three notes agree, and renames the ones set before (`pickHeardNote`).
- **A handpan's notes underneath:** the guided round's count step has two rows for a handpan, "On top" (the ding and the ring, up to 13) and "Underneath" (0–12, as the editor's bottom shell). The places underneath are drawn round the pan as in the editor, played after the top ones, matched as part of the total, and kept as the bottom shell by "Use my N notes".
- **Move notes (handpans):** handpans are laid out in many ways, so a custom handpan's tone fields can be dragged on the drawing to where they are on the real one (the editor's "Move notes", opened by itself after setting up a handpan by ear). Places on top stay on the pan, the ones underneath round it, and two never overlap: a drop on another place lands on the nearest free spot (`settlePanPlace` in `js/pan.js`). The positions are `layout.pos`, drawn by `renderPan` on every screen, kept in saves (and so synced) and in links (`pos=ding:250:250,ring-0:120:300`). "Put them back" clears them.
- **Close-up of flute holes:** a flute's long picture leaves its holes tiny on a phone, so wherever a fingering is shown large (Chords, Notes, practice, setup) the picture is cropped to its holes (`renderFingering(…, { closeUp })`, `fgCloseUpBox` in `js/ocarina-ui.js`), about 1.7–3 times as big, with the note name under them. The note grid's thumbnails keep the whole flute. On by default; Settings › Ocarina and flute › "Close-up of flute holes" turns it off (the synced `closeUp` preference).
- **Speed:** one speed for everything that plays (arpeggios, scales, fingerings shown note by note, previews), 25–150% of normal (`setPlaybackTempo` in `js/audio.js`, the synced `tempo` preference). It's a slider with presets (25%, 50%, 75%, Normal, 125%) in Settings › Sound and in the Speed sheet, opened by the "1×" button next to ▶ Chord on every chord card (`speedBtnHtml`). It replaces Slow / Normal / Fast (70% / 100% / 140% when read from old settings). Progressions keep their own bpm.
- **One kind of list: Playlists** (the owner, November 2026). Playlists and progressions were two ways to keep chords; now there is one, a **playlist**: chords in order, the same chord as often as you like, played in time with play levels, from ♡ or a pasted chord sheet (stored as a progression, kind `progression`). Each old playlist was copied once into one (`mergePlaylistsIntoProgressions` in `js/storage.js`: same name, chords and order, ids from the old playlist's so every device makes the same copy; the old record stays, marked `mergedInto`, as a backup). ♡ opens **Add to playlist**: the chord goes at the end, ✓ marks the playlists it is in. A playlist plays on **any instrument that has its chords**, by the notes, not the key (`progStepOn`: the same root and chord type found on this instrument, in its own notes or fingering); the Playlists tab shows the ones whose every chord is here and keeps the rest behind "Show N playlists with chords this instrument doesn't have". The player has a rewind button (back to the first chord) and Play from here after a chord is tapped. "Progression" stays only as the music word (well-known progressions in a key).
- **Song links and Share** (`docs/songs-next.md` §1; `js/links.js`): a song has an address, `/<family>/<slug>/songs/<song>` (custom notes and `/s/CODE` too), shown in the address bar while it is open; `/<family>/<slug>/songs` is the instrument's song list; `/song/<id>` is a song with the instrument still to be chosen: it opens on the instrument of mine it fits, or the picker with "Pick your instrument to play …" and the song opens once one is picked (`state.pendingSong`, `songOpenPending`). A linked song that doesn't fit the instrument opens its song list and says so. An ocarina or flute of my own keeps `#i/<id>/song/<song>`. Preview cards: "<Song> on <instrument> · Oakhum" (`linkPreview`). The song screen's app bar has **Share** (`shareLink`): the phone's share sheet (`navigator.share`), else the link is copied ("Link copied"), else a sheet with the link; back from a song opened by its link goes to the instrument's song list. `vercel.json`, `middleware.js` and the site's `APP_PATHS` all list `/song/:path*` (tested together in `tests/songlinks.test.mjs`).
- **Practising a song** (`docs/songs-next.md` §3; pure parts in `js/songs.js`, tested in `tests/songplayer.test.mjs`): under the song's controls, **Wait for me** and **Loop**. Wait mode turns the tuner on (and off again when it did) and moves on when it hears the note within half a semitone (`songWaitHeard`; any octave on a handpan, tongue drum or kalimba); the same note twice needs a new strike (a note begun after the last one counted, or twice as loud as it had faded to); rests and a missing note are stepped over (`songWaitTarget`); notes heard turn green; a line says what it is listening for; Play turns it off. Loop: one tap sets the start at the current note ("Loop from here"), the next the end ("Loop to here"), a third clears it (`songLoopTap`); Play, Wait and Back to the start stay inside it (`songNextIndex`); looped notes carry an accent bar. **On your instruments** lists the song on each other saved instrument, best first: Fits, One note missing, Doesn't fit (`songCoverage`), and opens it there; `songsAcross` is the same for a whole list (for the Songs tab). **Speed** now goes from 25% (was 50%), with a 25% preset, for everything that plays.
- **Website song pages** (`site/src/app/(site)/songs/…`, `site/src/lib/songs.ts`, `SongView`, `SongDemo`): `/songs` lists every song; `/songs/<song>` says which catalogue tunings can play it (by family, with the key it lands in, and those that lack one note) and plays it on the first well-known tuning it fits; `/songs/<song>/<family>/<tuning>` is the song on one tuning, only where it fits completely. The demo is the app's drawing or fingering and the app's sound, the song as notes in bars; "Open this song in the app" is the song's deep link. Song pages for the tunings in `FEATURED_SONG_TUNINGS` are built ahead, in the sitemap and indexed; other tunings' pages are made on demand with `noindex`. Words that aren't the song's own are the **Songs pages** document in Sanity (`songsPage`). An instrument is named with its count where two share a name ("C Major 17-key kalimba", `tuningTitle`).
- **Songs that almost fit** (`songFit` in `js/songs.js`; `docs/songs-next.md` §2): a song is also offered when the instrument lacks exactly one of its notes, that note is at most a tenth of the song's notes and is neither the first nor the last. The list shows the songs that fit, then **Almost fit: one note missing** (4 shown, then "Show all N"), each row saying which note ("without E5, 3 times"). In the player the meta line says "one note missing", the note is crossed out in the chips and the tab (a × in the R row, or in place of the fingering), nothing lights on the picture and a line says "E5 isn't on your handpan: leave it out or sing it"; Play still sounds it. A note is never swapped for another. A song is moved up to three octaves (`SONG_MAX_SHIFT`), so the smallest pendant ocarinas get songs.
- **Song order** (`songsInOrder`): songs known everywhere (`SONG_WORLD`) first, then those from countries that speak the browser's language (`SONG_LANGUAGE_ORIGINS`), then the rest, each group in the catalogue's order. A collection (the Latvian folk songs) is part of Popular for a browser in its language.
- **New songs** come from a published score through `node scripts/song-from-score.mjs <article wikitext>` (LilyPond in a Wikipedia `<score>`: relative, fixed and absolute pitches, Dutch, English and German note names, ties, repeats with endings in written order, named parts with `--voice`), then each bar is counted against the time. Eleven songs on few notes were added this way for pentatonic drums, kalimbas and flutes.
- **Song filters** (`songsForFilter`): chips **Christmas** (the spotlight from 15 November to 6 January: accent outline and a sparkle, and the list opens on it), **Popular** (every song but the collections in `SONG_COLLECTION_ORIGINS`, i.e. the Latvian folk songs) and **Countries**, a sheet of every country with songs that fit, most first, a collection marked as such; a chosen country shows as a chip with × (back to Popular).
- **Back to the start**: every player that can stop has a rewind button that goes back to the first note or chord: the song player (stopped, at the first note), a handpan playlist's auto-play (keeps playing if it was) and ocarina/flute practice.
- **Songs to learn** (`js/songs.js`, `viewSong`): well-known traditional and public-domain songs from many countries (folk, children's, Christmas), melody only, the most familiar first, as a section of every instrument's Playlists tab (8 shown, then "Show all N songs"), with a **Christmas | All songs** switch that starts on Christmas from 15 November to 6 January (`christmasSeason`; songs tagged `christmas`). Only the songs whose notes the instrument has are listed, each moved to where it has them (`songShift`; on an ocarina or flute, to keys without half-covered holes where possible), with "N more need notes your … doesn't have". A song opens its player: the picture with the note to play lit (the next one faint) or its fingering, the note, Play / Stop at the chosen speed (100 bpm at 100%, the same Speed button), ◀ ▶ a note at a time, every note as a chip to jump to, and **Goes well after it**: songs in the same key on this instrument first, then the same time, then the same country. Data: each melody was read from the score in its Wikipedia article (de, en or fr) by a LilyPond reader (relative and absolute pitches; Dutch, German, English and solfège note names, German assumed when a score uses `h` without saying so; rests written at a pitch; repeats with endings, ties, triplets, grace notes skipped) and its opening checked; songs whose score gives only the first line, the harmony instead of the tune, or a different tune from the familiar one were left out; the file is CC BY-SA 4.0 with that attribution, shown on the list and in the player. Pentatonic instruments (a Pygmy handpan, a pentatonic Native American flute) fit none of the first songs yet.
- **Lyrics** (`songLyrics` in `js/songs.js`; songs with `lyrics`): a **Lyrics** toggle in the song player (on by default, remembered and synced as `showLyrics`) shows the first verse: the words around the current note under the note, with the current syllable in the accent colour; a syllable under each note chip in the Notes view; and a fourth row under the tab (lines of the tab hold fewer columns so the words fit), printed with it. Data: one syllable per note with a trailing - when the word goes on, _ for a note that carries on the syllable before; read from the same score as the melody, with its slurs, and only where the score's lyrics line up note for note (46 Wikipedia songs); the 13 Latvian songs' first verses read from the Vītols scan in today's spelling. The credit line then reads "Melody and words from …".
- **The tab follows the music under the instrument** (`songTabFollow`): with the tab on screen, the picture, the current note and the words are a framed block (`.song-top.is-framed`) that sticks under the app bar, a little smaller, so the instrument stays in view; the tab moves beneath it as in a frame. When the current note moves to another line (playing, stepping, tapping, rewinding) or Play is pressed, the page turns at once so that line sits just under the block; a scroll by hand is left alone until the next change of line, and opening a song doesn't scroll. The player's controls (rewind, back, Play/Stop, next, speed) are the shared bottom `.actionbar`.
- **Song tab on flutes and ocarinas** (`songTabRows` in `js/app/views/song-tab.js`): the same grid (bars, counts, the lyrics row, the current note, print), with the note's name above each note and, instead of the R and L rows, the instrument's own tab. A flute (tin whistle, Native American flute) gets Grey Larsen's staff-based tablature (https://greylarsen.com/FreeDownloads/Tablature_System_Explanation.pdf): a line per finger hole, the mouthpiece end on top (as Flutopedia's "foot-end down" NAF diagrams), a gap between the hands, a dot on a line closes that hole, half a dot half-covers it, a ring with a tail opens them all, and a + row marks the second octave (blow harder). An ocarina gets the ocarina tab's picture of the fingering (filled holes closed) on the beat each note starts on, two columns wide, a second level where notes are closer than that, drawn back from a line's end. Ocarina lines hold 8 columns. The print hides the big picture (the tab has every fingering).
- **Song tab** (handpan, tongue drum, kalimba; `songTabHtml`, `songBars` / `songHands` in `js/songs.js`): the song player's **Tab | Notes** switch (Tab by default) shows the song like a handpan tab sheet: bars of columns counted "1 + 2 +" (every eighth a count in x/8; extra unlabelled columns where a note starts between counts), a dashed bar line on a pickup bar (the song's `pickup`), the new time above a bar where it changes (a song's `meters`, e.g. 3/4 and 4/4; the meta line then reads "3/4 · 4/4", `songTimeLabel`), an **R** row and an **L** row with each note's number in a pill coloured like the pan's strike badges (R cream, L teal), a line after a note while it rings; tapping a number goes to that note, and the current note is ringed. Numbers: a handpan's ding is 0, then its tone fields by pitch, bottom notes after the top ones; a tongue drum's tongues 1, 2, … by pitch. A kalimba uses kalimba (numbered) notation instead (`kalimbaNumbers` in `js/kalimbas.js`): 1–7 up the major scale from the key's first note, a dot above per octave up and below per octave down, # before a note outside the scale; the key is the one the tuning is sold in, or the major key that holds all its notes; R and L are the thumbs, and the picture's badges sit straight under each key, number only, coloured by thumb. The hand is the side of the drawing the note is on (`panPlaces`, so moved tone fields and rotation count), a middle note (a ding) the other hand from the note before. The picture shows the same numbers as badges on the notes the song uses (`strikeMarks`, a badge with no hand neutral). The printer button prints a clean sheet: title, the numbered picture and the tab, nothing lit.
- **Setting up an ocarina or flute:** its own steps in the shared setup (`#setup`, the same frame), not the drums' "play your notes". Which type (hole counts), then **Do you know its key?** (written on it or its box): the key notes as tiles, the common ones first (flute A, G, F♯, E, D, C; ocarina C, G, F), then which size if it comes in more ("The usual size" first). Knowing it is two taps and no microphone. "I don't know: listen" plays the lowest note to find the key and checks the scale fingering by fingering; "play it my own way" is free listening; Ready offers "Check it by playing". A type with one key (a tin whistle in D) goes straight to Ready. `setupWindKeys` builds the list from the type's charts.
- **Close to a known scale:** when the guided round's notes aren't a tuning Oakhum knows, the result names the common scale they are or are closest to, in any key (`scaleFits` in `js/setup.js`: minor and major pentatonic, Akebono, Kumoi, Egyptian, minor, major; the root preferably the lowest note, even over one note fewer off; a note off the scale heard in two octaves is the instrument's, not a slip). With one or two notes off it names them, says which note each may be (a semitone away, the way it sounded, one the drum doesn't already have), and offers "Play those two again", which clears just those places and listens again.
- **Did we hear it right?** Every screen that shows what Oakhum heard asks: the setup's match ("Yes, that's it" / "Not quite, let me choose"), the "couldn't tell" screen, the end of the wind round and the Listen panel ("Send us the recording"). The answer is a PostHog event, `listen_check` with `result` right / wrong / reported / skipped, so the share of setups heard right can be watched.
- **The listening report** (`listenReportSheet` in `js/app/views/listen-report.js`): one shared sheet for every instrument. It shows what was heard, asks what was wrong, plays back the recording (switch on by default, with a note that it may catch voices) lets them add a photo of the instrument (shrunk to 1600 px, about 300 KB, stored with the report and attached in Jira) and asks for an email to hear back. While Listen is on, `js/tuner.js` records the microphone (`recordMic`, `micTakes`: the last three takes, five minutes each, in memory only). The sheet posts to the website's `/api/listen-report`. The report is kept in the Studio (Listening reports, under the `listenReports.` id path, so the public can't read it) and, when the `JIRA_*` variables are set, opened as a Jira issue with the recordings attached.
- **Ocarinas and flutes by ear:** the guided round takes each note relative to how the lowest one sounded, within two thirds of a semitone (`SETUP_WIND_TOLERANCE`): a Native American flute blown softly, or one tuned to 432, plays a quarter tone flat.
- **Fixing a report:** `node scripts/replay-listen.mjs <recording> --family <family>` runs the recording through exactly what the app does (`collectHeardNote` is shared), prints each note as it's taken and the best matches. Turn the measured pitches into a test, fix, then write back to the email on the report.


### Makers and shops (docs/makers-programme.md)

Makers get their own screens, but no parts of their own: everything is `uiAppBar`, `uiRow`, `uiField`, `uiSeg`, `uiSwitchRow`, `uiSheet`, `uiEmpty`, chips and the `.set-form`. The screens are in `js/makers-ui.js` (part of the bundle; it uses `app.js`'s state and shared parts), the checks and texts in `js/makers.js`.

- **Made by** (`madeByRowHtml`): one slim row under the app bar of an instrument opened by an approved maker's code, the same on every family (it hangs off `handpanAppBar` and `ocHeader`): the maker's logo (or initials on a tile, `makerLogoHtml`), "Made by **Name**", a chevron. It opens the **Made by sheet** (`madeBySheet`): logo, name, "Maker · Town, Country", the story (in the maker's own language, marked with `lang`), the website, "More from this maker" (their page on the website) and "Report this profile". A saved copy keeps the row.
- **Who made it is the server's word only.** `open_shared_instrument` says who shared a code; anything called `madeBy` inside shared data is dropped (`sharedOpening`), and a custom link never carries a maker.
- **Settings › Makers and shops (`#maker`)**: a guest or an account without a profile sees the pitch (four rows and one primary button, which opens the save sheet with maker words for a guest). With a profile: a **status card** (`.maker-status`: waiting, live, not yet, hidden), Profile rows, Your instruments, and for admins "Requests and reports".
- **The profile form (`#maker/profile`)**: one `.set-form` in a list card: name, the page's address (follows the name until edited; fixed once approved), Maker / Shop (segmented), what they make (chips, `aria-pressed`), town and country side by side (stacked under 420px), website, logo (a file button; the picture is shrunk to 256px on the device), story, a note for the reviewer, and a switch for the directory. Errors show under their field, and one line above the button.
- **Requests and reports (`#maker/review`)**, admins only: a card per maker (`.maker-review-card`) with Approve, "Not now…" or "Suspend…" (both open a confirm sheet with a sentence the maker will see), and reports as rows with Done.
- **Your instruments** on `#maker`: every instrument of the account as a row (family icon, name, its code and how many serial numbers), "Add an instrument" (the Play picker, as for any player) and "Import a list".
- **One instrument's codes (`#maker/i/<id>`)**: a card with the code in large letters, its address, and Copy link / QR card / NFC tag / Open; the "Made by" switch; then Serial numbers as rows (No., code, Card, NFC, a bin to retire) with "Add serial numbers" (a sheet with one field: `17, 18, 21-30`) and "Print all cards".
- **The QR card sheet** (`makerCardSheet`): the card as it prints (always black on white, on the `--qr-bg` panel), a segmented Cards / Stickers, SVG for one card, and "Print or save as PDF", which opens a page of A4 sheets (`qrSheetSvgs`, `qrPrintDocument` in `js/makers.js`). **The NFC sheet**: the link with `?via=nfc`, three steps, and the on-metal warning.
- **Import a list (`#maker/import`)**: a monospace text area, "Choose a .csv file", "Show an example", "Check the list"; then a preview list where each row says what it will make, or in the error colour what is wrong with it (those rows are skipped), and one primary button with the count.
- **A maker's instrument keeps its code's address** (`/s/CODE[/chords]`, `makerCodePath`) until the visitor saves it, so a reload, Copy link and a second scan all open the maker's instrument.
- **Stats (`#maker/stats`)**: a segmented period (7 / 30 / 90 days); **stat tiles** (`makerTilesHtml`, `.maker-tiles`: three to a row, the number large, its label under it) for the headline numbers; **one bar chart** (`makerBarsHtml`, `.maker-bars`): scans a day, a single series in the accent colour so it has no legend, 2px between bars, rounded tops, the busiest day named in the head, first and last day under the axis, and each bar says its day and number on hover or keyboard focus. Sources and countries are rows with the number at the right and a thin share bar under the label, never a pie. "By instrument" rows open the instrument, where each code's row says "12 scans · saved · last scan 3 days ago". Three of the tiles repeat on the maker's home and on an instrument's codes screen. The table view of the chart is the CSV export.
- **For your shop page** (`makerEmbedSheet`): a row on the instrument's codes screen opens a sheet with the one line of HTML to paste (read-only, monospace), "See it" and "Copy the code". On the website the embed is `EmbedShell` around the same demo components as the tuning pages; `HandpanDemo` takes a maker's saved notes (`layout`) as well as a catalogue scale.
