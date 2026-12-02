# Changelog

## 0.2.2

`phonux build` now uses `cross-spawn` 7.1.2 in place of 7.0.6, which carried a Windows command-injection advisory (GHSA-ghv9-86vm-4v8m,
batch files started with unescaped arguments). No API, setting or saved-file change.

## 0.2.1

A performance fix; no API, setting or saved-file change. The row no longer reads the computed style of its root on every layout
effect: it reads it only while an animation could be drawing a `translate` there, which skips a forced style recalculation per
effect. In a jsdom test of a phone Spaces sheet this brought a 249 s run back to 173 s, the time 0.2.0-rc.8 took (167 s).

## 0.2.0

The release audit report for this version, with the findings fixed and the ones still open, is [docs/audits/0.2.0.md](docs/audits/0.2.0.md).

### Upgrading from 0.1

0.1.0 was followed by eight release candidates, each with its own Breaking and Migration notes further down; this is the
path from 0.1.0 to this release, in the order to do it. The 0.1.0 package is MIT; everything after `0.2.0-rc.8` is
MPL-2.0 (see the README's License section).

1. Install the peers this version asks for (README, Install): `react` and `react-dom` 19.2.8 or newer, `@mui/material` 9.3.1 or
   newer with `@emotion/react` and `@emotion/styled`, and `motion` 13.3 or newer 13.x. `motion` 14 does not satisfy the peer range.
2. Rename the 22 deprecated aliases 0.1.0 still exported (rc.1, "Removed"): `PhoneAPIs` is `Host`, `PhoneAPIsProvider` is `HostProvider`
   (its prop is `host`), `usePhoneAPIs` is `useHost`, `PhoneView` is `Panel`, `PhoneFrame` is `PanelFrame`, `createFakePhoneAPIs` is
   `createFakeHost`, and so on; the full list is in rc.1.
3. Start the app from templates (rc.3 and rc.4): `definePanel({ id, view })` and `createWorkspace({ templates })` replace
   `registerView` and `resolveView`, which are gone, and `createWorkspace` now renders itself. An app that renders the row by hand
   passes `mount: false`, and wraps it in `PhonuxThemeProvider` in place of its own MUI `ThemeProvider` (rc.6).
4. Replace panel widths: `formFactor`, `formFactors`, `setFormFactor` and the tier names are gone (rc.4). Phone is `slots: 1`, tablet
   `slots: 2`, and `maxSlots` caps it. `draggable` and `placeable` are one setting, `movable`. `usePanelHidden` is removed; a view
   that parks unmounts, and rc.7 removed parking for room altogether, so a row that overflowed now scrolls (`tuning.maxLivePanels`
   caps loaded content).
5. Check what the library no longer carries: the USB phone-detect prompt (rc.3), the closed-pages panel, `Host.history` and
   `Host.settings` (rc.6), pinning (rc.6), `PanelFrame`'s content padding and scrollbar styling (rc.4: the view owns its padding and
   scrolling), and the settings rc.4 and rc.7 removed. In development a removed setting that is still passed logs one warning.
6. Move the theme to `PhonuxTheme` (rc.6): `createWorkspace({ theme })` takes CSS colors and a corner, with the fields named
   `card`, `foreground`, `border` and `radius`; `sx` on a header button or drag handle is a plain CSS style object.
7. Saved files: a 0.1.0 workspace file restores unchanged. A file this version writes holds no counter ids, so 0.1.0 reads it as invalid
   (rc.4). A column that uses `sideBySide` still writes a version 1 `ColumnState` with an optional `side`, so an older phonux keeps
   its workspaces and drops only the side-by-side layout. Keep the old library out of an app that shares a saved workspace file
   with the new one.
8. New in this release and needing a decision, not a rename: `ShareSheet` opens on Link for a file, `PhonuxLabels.offerAccept` is a
   function and `offerTitle` takes the kind as a second argument, `RowNumbers.stuck` is gone, the row's root element is a wrapper
   (`data-row-root`), and `edgeHold: 'both'` has no equivalent in `sticky` (see Changed and Deprecated below).

### Added

- The grab strip opens a menu on a click, a tap, Enter or Space: Move left, Move right and Close, each drawn only when the
  panel can do it. A person who cannot drag, or who is on a touch screen, can now reorder and close a panel from the default
  frame. `DragHandleProps` gains `onClick`, `aria-haspopup` and `aria-expanded`; spread them with the rest of the handle, as
  the default frame does. A close by the menu or by Delete moves keyboard focus to the grab strip of the panel that takes its
  place instead of leaving it on the page body.
- A fullscreen panel draws a pressed Fullscreen button in its corner that shrinks it, so a phone or tablet with no Escape key
  has a way back.
- The undo-close toast keeps the undo window open while it has the pointer or focus, and the window starts over when it lets
  go; a person who needs longer than 10 seconds to reach Undo is no longer cut off. `ProvidedPanels.holdUndo(on)` is the call.
- A row step by arrow key says which panels came into the window, in the workspace's live region, from the names the slots
  already carry.
- Share sheet, people who left or declined. A `ShareMember` with `status` `'left'` or `'declined'` (and `since`, epoch
  milliseconds) moves out of the members list into a quieter group under `No longer in this space` (the item's kind, so
  `playlist` reads right). Each row has a grey Left or orange Declined tag, the access they had, `Left, 3 days ago`, and
  full-width Invite again and Remove buttons; there is no role menu and no more button. `joined` is ignored when `status`
  is set. `onInviteAgain(id, role)` draws Invite again, and `onRemove` is reused for Remove; each button is drawn only
  with its callback. `canInviteAgain: false` hides Invite again for a person the app cannot invite, and an empty `name`
  shows `Unknown account` with Remove only. A row is named for assistive technology as `Dana Okafor left 3 days ago`.
  A note under the group says they stay until removed and that removing gives the space new keys. Nothing is drawn
  when the group is empty. New labels: `shareGoneHeading`, `shareLeft`, `shareDeclined`, `shareGoneSince`,
  `shareGoneRow`, `shareUnknownAccount`, `shareInviteAgain`, `shareInviteAgainTo`, `shareRemoveFrom`, `shareGoneHint`.
- Share sheet, safety code. A joined `ShareMember` can carry `safety: { state, code? }` (`MemberSafety`, state
  `'unchecked'`, `'checked'` or `'changed'`). With `onSafetyCodeOpen` the row says `safety code not checked` and has a
  small Check button (Review on a changed key); `checked` puts a green shield on the avatar. Pressing it reports the
  id and opens a full page inside the sheet: the 60 digits as 12 large numbered groups, a Numbers or Show QR switch (the
  QR holds the 60 digits without spaces), They match (`onSafetyCodeMatch`, then the sheet leaves the page), They do
  not match (`onSafetyCodeMismatch`, then a line telling the user not to share anything private until they check again
  in person, and Back). A changed key opens the same page with a warning box and the new code, Accept new key
  (`onAcceptNewKey`) and Not now. The sheet only draws and reports taps; the app holds the codes and the checked state.
  Each action is drawn only with its callback. Scanning with the camera is not part of the sheet. New labels
  start with `shareSafety`, plus `shareMemberSafetyLine`.
- Sticky panels. The panel setting `sticky` (`'off'` by default, `'start'` or `'end'`) takes the panel's slots out of the
  scrolling row at that end of the row, and the panel never moves while the row scrolls: `[sticky | row of 4]`,
  `[sticky | row of 3 | sticky]`, `[sticky | sticky | row of 3]`, up to every slot. It takes its slots whether or not the
  row would overflow, and no panel is ever cut off. `stickyRank` (an integer, 0 by default) says which sticky panel stays
  sticky longest when the window narrows: the higher rank stays, and of equal rank the later panel in the row gives up first.
- `tuning.minScrollSlots` (default 1, 0 or more): the fewest slots the scrolling row keeps. When the window is too narrow
  for the sticky panels and that minimum, the panel with the lowest `stickyRank` goes back into the scrolling row (of equal rank,
  the later panel in the row goes first) and is sticky again when room returns; its setting never changes. A window of one slot has
  no sticky panels. With `minScrollSlots` 0 every slot can be sticky; a panel that is not sticky still gets a one-slot row.
- `useProvidePanels(...).rowSegments` (and the `RowSegment` type) reads the row as `{ kind: 'sticky', panelId, slots, side }`
  and `{ kind: 'scroll', slots, panelIds }` segments, left to right.
- `usePanelDots(...).sticky` lists the sticky panels by side: they get no dot and the app draws a small square at that end
  of the bar. `selectDot(id)` with a sticky panel's id focuses the panel.
- Side by side. A column made with `createWorkspaceColumn({ sideBySide: true })` shows several workspaces at once, each with its own
  row, sticky panels and dot bar, in whole slots of one phone and one gap (6 at 2560 px: 2 spaces of 3, 3 of 2 or 6 of 1). New on the
  handle: `shown` (`ColumnShown[]`: `workspace`, `slots`, `rowSlots`), `showSide(workspace, { at? })`, `hideSide(workspace)`,
  `setSplit(rowSlots)` (all three answer `{ ok: true }` or `{ ok: false, code, message }` as `SideResult`, with `SideRefusal` codes
  and never throw) and `focusSide('left' | 'right')`. `step` acts on the focused side and skips a workspace shown elsewhere.
  A narrow window gives up sticky panels first (lowest `stickyRank`, then the later panel in the column), then the sides the person is
  not in give up slots, each down to `max(1, minScrollSlots)` row panels, and only then the current side; the space farthest from the
  current one leaves only when each side cannot keep that, and a wider window restores them all. `step` onto a workspace the window
  left out makes it current and it keeps its own saved side, so the window plans again around it and every saved side survives, and
  after the window widens the saved order and split come back; a workspace with no saved side takes the current one's, and that
  side is gone. Cells never move in the DOM, so no web view reloads and no scroll position resets as the window shows other spaces;
  Tab is steered across them instead, so Tab and Shift+Tab walk the spaces left to right as they are drawn, with each divider between its
  two cells, whatever order the column lists them in. Inside a space the browser alone moves focus, so everything it stops at is
  walked: a web component's controls, an audio or video player's buttons, a date input's fields. The column acts only on its own
  elements: zero-size sentinels (`data-column-sentinel`) at the ends of the column and of each cell catch the step out of a space and
  send it to the divider, and a Tab on a divider is handed back to the browser at the next space's start. Where the space drawn
  first (last) is also the first (last) shown one in the DOM, which is every layout drawn as mounted, the column has no tab stop of
  its own there and costs no press. Where the two orders disagree at an end, Tab into or out of the column at that end rests for one
  press on the column's sentinel, which is not drawn. The dividers take focus and are reached by Tab through the column only
  (`tabindex="-1"`). DESIGN.md "Side by side" has the rules and what the row still chooses by itself.
  A panel row's Tab hand-over cancels the key only when its target took focus, in a column or out of one, so a row whose next element
  is inert under a modal dialog no longer holds the person on the dialog's last button.
  A row whose panels were reordered, with nothing tabbable after it in the page, no longer keeps Tab (and Shift+Tab) going round
  between two panels, side by side or in a row alone: from the last panel on screen focus is parked on the row's last element in the
  DOM, and the browser's step leaves the page from there.
  A button inside a closed `details` or under `content-visibility: hidden` no longer counts as a panel's last or first tab stop, so Tab
  from the real last stop of a reordered panel is handed to the panel drawn next, which was passed by.
  A draggable divider between spaces snaps to whole slots and is a `role="separator"` slider
  (Left and Right, Home and End, double click evens the split), spoken as "Research 2 panels, Trip food 2 panels" through the new
  labels `splitDivider(left, right)`, which names the two spaces it parts, and `splitValue`. The divider's `aria-controls` names the cell
  on its left.
- `ColumnState` carries an optional `side: { shown, split }`, written by a column made with `sideBySide`. The record stays version 1,
  so an older phonux reads the workspaces and ignores `side`; a record with no readable `side` reads as only the current workspace
  shown. `ColumnState.version` is typed `1 | 2` because a version 2 record from a development build is still read; nothing writes it.
- `arrowKeyBelongsElsewhere` is now also true for a key aimed at a `[role="separator"][aria-valuenow]`, the divider between spaces, so an
  app's own arrow handler leaves its arrows alone as it does for a slider.
- `TrustScreen`: the props-driven code exchange that adds someone the person trusts. The person makes a code (shown as
  text and a QR code) or joins with one, waits for the other side, and answers; the maker chooses how long the other side
  may send. The app passes a `TrustExchanges` object (invite, join, the exchange left open, and why a call failed) and
  places the screen in its own dialog or page. Its words are new `PhonuxLabels` keys (`trust*`).
- `ShareSheet`, `OfferCard` and `SharedList` take an item of any kind (`ShareItem`: `space`, `playlist`, `track`, `page`,
  `file`, or a kind the host names), so one share view serves every app. `ShareSheet` draws the item's header row, opens on
  People for a space or playlist and on Link for any other kind (`defaultTab` still overrides), and its People tab has an
  invite field with a Can edit or Can view choice (`onInvite`), the people already on the item with a menu to change their
  role or remove them (`members`, `onChangeRole`, `onRemove`), and the trusted people with Send. The access choice is not
  drawn for an item others cannot edit. `OfferCard` says `<who> shared a <kind> with you`, takes `acceptLabel`, and has a
  Not now button (`onNotNow`). A `SharedRow` takes `itemKind` and `icon`. New types `ShareItem`, `ShareKind`, `ShareMember`
  and `ShareRole`, and new `PhonuxLabels` keys (`shareKind`, `shareKindPlural`, `shareInvite*`, `shareCan*`, `offerNotNow` and others).
- `QrCode`: a QR code of a string, black on white in any theme, for `ShareSheet`'s `qr` and anywhere else.
  `qrcode-generator` 2.0.4 (MIT, pinned exactly) is a new runtime dependency.
- `createWorkspaceColumn({ enterSide })`: the app names, for each switch, the side the workspace becoming current comes in from
  (`WorkspaceEnterSide`: `'left'`, `'right'`, `'above'` or `'below'`), and the one left goes out the opposite way. It is asked with
  the workspace left and the one arrived at on `scrollTo`, `step`, the neighbor buttons and the removal of the current workspace,
  and not for a move to a space the window already shows side by side, which only moves focus. With it, Reduce Motion turns a switch
  into a 150 ms fade in place instead of an instant swap. Without it a switch goes up or down by index, as before.
- `createWorkspaceColumn({ homeWorkspace: id })`: a permanent home workspace. It is always first, `removeWorkspace` and
  `reorderWorkspace` refuse it, and an `index` or `toIndex` of 0 for any other workspace lands at 1. Off by default.

### Changed

- README: the install is the plain `npm install phonux`, plus the peers with `motion@13` (the plain `motion` installs 14, outside the
  peer range, and leaves a tree every later `npm install` and `npm ci` refuses with `ERESOLVE`); it lists the exact peer minimums.
  The dependency, `dist` branch and repository-visibility lines are corrected, the stale parking lines are gone, and sticky panels,
  side by side columns and the share and trust components each have a section with an example the tests type-check. The pack
  smoke refuses a README that installs `phonux@<tag>`.
- Licenses: `THIRD_PARTY_NOTICES.md` carries the Apache License 2.0 text for the Material Icons, credits `@mui/icons-material`
  (MIT, Copyright (c) 2014 Call-Em-All) for the paths taken from it and names the QR Code trademark. The README names the
  copyright holder (Copyright (c) 2026 Joseph Reed), gives the MPL Exhibit A notice once for every source file, and `package.json`
  has an `author`.
- Tests and the phone demo use `example.com`, `example.org` and `example.net` addresses; a test fails on an address on any other domain.
- The release workflow publishes in two jobs. One installs with `--ignore-scripts`, runs the gate and packs `dist/`; the other,
  which holds the npm trusted-publishing identity and runs no repository code, publishes that exact tarball (checked against
  its sha256) with provenance. The `NPM_TOKEN` fallback is gone, a ref must be a full sha on `main`, and a private repository stops
  the publish instead of dropping provenance. A final version publishes under `latest`, which moves it off `0.2.0-rc.5`. The pack
  smoke refuses a manifest whose `license` is not the source's SPDX id (`MPL-2.0`).
- A sideways wheel or trackpad scroll now asks the row for whole panels instead of dragging it: the row glides to each stop
  itself, more scrolling extends the same glide, and a long slow scroll keeps queuing the next panel while it goes. The pause
  timers that guessed where a scroll stopped are gone.
- In a scrolling row a one-panel-wide panel shrinks as it leaves an edge, into the middle of the next place beyond it, and grows
  as it arrives, on a slightly slower clock so a fast scroll shows smaller panels. Wide panels and Reduce Motion do not shrink.

- phonux is licensed under the Mozilla Public License 2.0, in place of the phonux Public License 1.0.0. Versions already
  published keep the license they shipped under.
- `ShareSheet` without `defaultTab` now opens on Link for a `file` (it opened on People). `PhonuxLabels.offerTitle` takes the
  kind as a second argument, and `offerAccept` is now a function of the kind's plural, so a host that supplied a string must
  supply a function. The default words of the offer card and the People tab no longer say "file" or "accept".
- `sticky` replaces `edgeHold` as the sticky-panel model: a sticky panel always takes its slots at its end of the row, whether
  or not the row would overflow, and when the window cannot hold them the `stickyRank` fallback puts the lowest-ranked one
  back in the scrolling row. Sticky panels are drawn outside the scrolling strip, as flex siblings
  (`[start group][strip][end group]`), so no sticky position is computed per frame. The row's root element is now a wrapper
  box (`data-row-root`) holding the strip's window.
- `RowNumbers.stuck` is gone, and `RowNumbers.held` lists the sticky panels. A slot that turns sticky or stops being sticky
  is drawn again in the other place.
- `edgeHold: 'both'` (a panel that sticks once the row scrolls past it) has no equivalent in the sticky model and is read as
  `sticky: 'off'`, with a development warning.
- A panel's header and footer now sit on a solid band: the frame's surface (`background.paper`) with its 1 px divider
  edge, opaque in light and dark, so their words read the same over any page or background picture behind the row. The
  band is drawn on their own floating boxes and adds no height to the panel. A caller's `sx` still layers over it.

### Deprecated

- `edgeHold` is the old name of `sticky`. Reads and writes of it keep working: `'left'` is written as `'start'` and `'right'`
  as `'end'`, in a settings layer, in a saved layer and in a `configure` patch, with a development warning, and `'both'`
  reads as `'off'`; a `sticky` in the same layer wins. A resolved value (`getSettings().value`) still has a read-only
  `edgeHold` derived from `sticky` (`'start'` reads `'left'`, `'end'` reads `'right'`, `'off'` reads `'off'`). `edgeHold` stays
  in 0.2.0; it is deprecated and will be removed in a later minor release.

### Fixed

- A view that throws while rendering no longer blanks the whole workspace, or every workspace of a column, at every launch. Its
  panel draws a failed state in the library's frame, with the header (so it can be closed) and a Try again, the error still goes
  to `onError`, and every other panel stays drawn. A `PanelLoader` whose `load` throws before it returns a promise shows its
  failed view and Try again instead of taking the panel down, and one whose `placeholder` throws loads without it.
- A saved record that could not be read is no longer saved over. A column or workspace whose `load` rejects or throws, a column
  record of a version phonux does not read, and a workspace file that is not a version 1 file are reported through `onError`,
  and that column or workspace then saves nothing until it is made again, so the stored record stays as it was. `null` still means
  nothing is saved and saving goes on. In a column record of a known version, one workspace entry that is not well formed no longer
  costs the whole list: it is dropped and reported, and the others are kept.
- `ShareSheet`, `OfferCard` and `SharedList` no longer throw `MUI: Unsupported var(--phonux-primary) color` under the library's own
  theme (the default mount and `PhonuxThemeProvider`), which blanked the whole row. Their tints now come from the theme's own
  `alpha`, which reads a CSS variable.
- `phonux build` hands `PHONUX_KEYSTORE_PASSWORD` and `PHONUX_KEY_PASSWORD` only to the `jarsigner` step. The web and desktop
  scripts, `cap`, Gradle and `xcodebuild` used to inherit them, so anything one of those printed or bundled from its
  environment could reach `.phonux/build/logs/`, the terminal or the shipped web build. Whatever a step prints, a password's
  value is replaced by `[hidden]` before it is written to the log.
- `TrustScreen`'s note under the code no longer promises 24 hours whatever the exchange says: `PhonuxLabels.trustCodeNote` is now a
  function of the whole hours left (from `endsAt`), and its default reads `Works for 6 hours, for one person.`; a fresh 24 hour
  code reads as before. The hours-left line while waiting no longer stops at 24 for a code that lasts longer.
- `QrCode` holds the UTF-8 bytes of its `value`. It kept only the low byte of each character, so `Ł` drew the code of `A` and a link
  with a Japanese name scanned as other text; text with non-ASCII characters now draws a different code than before (ASCII,
  such as the safety code, is unchanged). A value over 2331 bytes threw `code length overflow` while rendering and took down
  the tree around it; it now draws a tile with no modules and `data-phonux-qr-error="too-long"`.
- `npm run release:check` and the rc branch check printed with its publish command now refuse a working tree with uncommitted or
  untracked files, for every version, and compare a final version (no `-rc.N`) with `origin/main` after a fetch: HEAD must be
  on it. A final used to pass on a dirty tree at any commit.
- Share sheet: the safety code is drawn for the owner's row as it is for any other joined person. A changed key on the owner
  used to show nothing (no warning line, no Review, no shield for `checked`, no Check for `unchecked`); the row now says
  `Owner, sharing key changed` and so on, and the Owner word at the right is drawn only when there is no such line. The
  user's own row and a pending invite still draw none.
- MUI buttons under the library theme show a 2 px focus ring in the theme's accent when reached by keyboard; with the ripple
  off they showed nothing. The editable panel title shows one too, and the `Untitled` placeholder is no longer the disabled
  grey.
- The side-by-side divider's line is drawn at 3:1 against the page at rest, in light and dark.
- A closed panel leaves at once under the system's reduced-motion setting, with no `MotionConfig` around the row. Panels that
  move into the gap still slide, as before.
- Arrow keys in the header toolbar and the size menu follow the drawn side under right-to-left.
- The development warnings (removed settings, `edgeHold`, deprecated host verbs, old API levels, ids, a hand mount) now print in
  a browser bundle that defines `process.env.NODE_ENV` but has no `process` global, where they were skipped.
- The trust screen's Copy says so when the clipboard refuses and selects the code to copy by hand; each step with no field of its
  own takes focus on its title; the unselected how-long buttons pass 4.5:1; the join code field names its error as its
  description. Picking a width says the new width in the live region.
- `phonux build` signs the Android bundle with `SHA256withRSA` and `SHA-256` instead of SHA-1, which current JDKs treat as
  unsigned, and runs Capacitor as `npx --no-install cap`, so a project without `@capacitor/cli` installed fails instead of
  downloading an unrelated package from the registry.
- `phonux build` no longer puts the Android keystore passwords on any command line, where another local user could read
  them from the process list. A signed Android build now runs Gradle's `:app:bundleRelease` and then `jarsigner` with
  `-storepass:env PHONUX_KEYSTORE_PASSWORD` and `-keypass:env` (`PHONUX_KEY_PASSWORD`, or the keystore password when that
  is unset), the same task, signature settings and output file `cap build android` produced. `jarsigner` comes from
  the `JAVA_HOME` the build found, else from `PATH`.
- On Windows, `phonux build` starts its commands through `cross-spawn` instead of `shell: true`, so a keystore path or
  any other argument holding shell characters is passed as one argument and never runs as a command.
- Switching workspaces again while a switch is still sliding carries on from where every cell is drawn: the workspace that was
  leaving no longer vanishes at once, and a switch back reverses from where it stands. The workspace arriving starts just past the
  ones still in sight, so it never starts over one of them.
- A workspace that is new and made current in the same turn (the neighbor buttons' New space) now slides in; it used to appear in
  place while the one left slid away.
- A row with room to spare glides to its new centre when a panel opens, closes or changes width, on the same clock as the
  panel that caused it. It used to jump half a slot in one frame while only the arriving or leaving panel moved, so the root
  panel visibly snapped; the same jump landed when a window resize settled on a new phone size. A narrowing row's clip
  glides with it, so a panel sliding into a closed one's place is never cut on the way.
- In a side by side column, a row moves with its cell at once when the cell is placed again (a split change, a space shown or
  hidden, a resize) instead of gliding across the cell from where the cell used to be.
- On a reload the row stays hidden until the restore settles, so the root panel no longer shows alone in the middle and then
  jumps aside when the restored panels land. If the restore has not settled after a second, the row shows
  what it has, in place, rather than staying blank.
- A slow sideways wheel (a finger creeping on a trackpad) that pauses no longer sends the row gliding to the next stop under
  the resting finger: a slow gesture waits 350 ms for its next wheel instead of 90 ms. A lift still settles at once.

## 0.2.0-rc.8

### Added

- `ShareSheet`, `OfferCard` and `SharedList`: three props-driven MUI components for sharing a file. `ShareSheet` has the
  In person (QR code), People (send to trusted people, with `Sent` for those already sent to) and Link (copy, more apps,
  when it ends) tabs; `OfferCard` is the "<name> wants to send you a file" card, all text with no picture of the file or sender;
  `SharedList` is the By you / With you list, with Renew on an ended row and a menu on the others. The app passes data and
  callbacks; the components fetch and store nothing. Their words are new `PhonuxLabels` keys (`share*`, `offer*`,
  `shared*`), and each component also takes a `labels` prop for its own words.

## 0.2.0-rc.7

rc.7 replaces the panel row. From rc.6 to rc.7 the row is one continuous strip drawn by Embla Carousel 8.6
(`embla-carousel` 8.6.0 and `wheel-gestures` 2.3.0 are new runtime dependencies, both MIT, pinned exactly):
every panel has its slot on the strip, the window shows whole slots, and nothing parks for room any more. The
settings that only meant something to parking are removed. Hosts that set none of them need no change.

### Changed

- The row is one strip that rests on the slot grid. A mouse wheel or trackpad moves it 1:1 (no speed curve or
  coast of its own); once the wheel is quiet 500 ms (150 ms after a momentum wheel) it rests on the stop ahead if
  the gesture covered a quarter of the gap from the stop behind, else on that stop. It stops flat at both ends.
  A mouse drag on the row's surface, the bare arrow keys, `stepRow`, `feedRowWheel` and the dot bar move the same
  strip. While a wheel holds the row, no other input moves it back.
- Pages wholly outside the window are `inert` (no focus, key or pointer; style them with `[data-row-slot][inert]`).
  A page focused while cut comes into view; a newly opened page, a show or `panel.scrollTo()` glides the row to it.
- A panel opened, closed, moved or resized left of the view, or a window resize, leaves what is on screen still: the
  page at the window's left edge stays put in every frame.
- A wide (multi-slot) page may rest with only part of it in the window at the edge; the stops are one per slot.
  `tuning.chrome.fitVisibleMaxSlots` lays its header over the part shown.
- The Workspace (root) panel is an ordinary page of the row: it scrolls with the strip and stays where it is put.
  `panels.summonRoot()` moves it in the page order to the slot just outside the view and glides it in, as a
  person's move the saved order keeps. `panels.rootView()` reads `'shown'` or `'away'`.
- `tuning.maxLivePanels` counts every collapsible panel: a panel far from the window draws a same-width placeholder
  instead of its content and mounts again when it comes near (`Workspace`'s new `rowNearSlots`, default 2). Fixed
  columns and a panel being dragged stay loaded. With no cap every panel stays loaded.
- `edgeHold` 'left' and 'right' keep the panel whole one gap beside the strip; 'both' scrolls with the strip until it
  reaches the window's edge and sticks there.
- The row's rest is saved with the panels once a person's move has stood still 150 ms, and a relaunch starts there.
- `PanelsInput.onPanelRect` reports `moving` rects through a row scroll and a `settled` one where the panel rests.
- `phonux/testing/row`'s `drag()` reorders on the strip (jsdom's unset margin now reads as 0px).
- Drag to reorder edge-scrolls the strip at the window's edge; Escape returns the row and the order.
- A size glide (View Size, a phone-model change) and Fullscreen ease the panel's real box, so content is laid out
  at its drawn size on every frame (rc.6 scaled it).
- `PanelHandle.move(by, 'code')` no longer scrolls the row; a `'person'` move still follows `scrollOnMove`.
- The View Size menu is a popover of buttons that works by keyboard; its current size is `aria-disabled` and
  `aria-current` instead of `disabled`, so a screen reader reaches it.
- The default English labels say "space": `New space`, `Space name`, new workspaces `Space 1`, `Space 2`.
  Saved names, ids and attributes are unchanged.
- A row of hand-built 0.1.0 entries (no settings) scrolls like every other row and may draw at slightly different
  widths: it no longer prices its panels beside the fixed columns.

### Added

- `usePanelDots`: the oval slider takes the keyboard (ArrowRight and ArrowUp one stop on, ArrowLeft and ArrowDown
  one back, Home and End to the ends) and carries `aria-valuetext` from the new label `dotBarView`; the hook takes
  an optional `labels` input. It works on any scroller with `data-row-scroller`, not only the Workspace's.
- `panels.subscribeMoves(listener)` and `PanelMove`: `{ id, source }` for every panel a completed move or place
  changed, `source` `'person'` or `'code'`.
- `panels.rootView()`, `panels.summonRoot()` and the `RootView` type.
- `PanelsAPI.closedByPerson` (optional): the closes the person made, for a host that draws its own undo notice.
- `WorkspaceColumnHandle.reorderWorkspace(target, toIndex)`.
- `tuning.chrome.fitVisibleMaxSlots` (1 to 64, default 2) and `tuning.chrome.where` (`'outside'` or `'inside'`),
  with `CHROME_INSIDE_ATTRIBUTE`, `CHROME_SHOWN_ATTRIBUTE` and `PANEL_CHROME_INSET_PX`.
- `PanelLoader` (`PanelLoaderProps`, `PanelLoadFailure`, `PANEL_LOAD_TIMEOUT_MS`, `PANEL_PLACEHOLDER_WINDOW_MS`)
  and the labels `couldNotLoad` and `tryAgain`.
- `packWorkspaceTiles` and `WorkspaceTileRow`.
- A template's own `firstPressFocusOnly` overrides the workspace's for its panels.
- `stubRowDom(window)` on `phonux/testing`: fills in what the row reads that jsdom lacks (`matchMedia`,
  `IntersectionObserver`, `ResizeObserver`, `CSS.escape`, a margin of `0px`, the row's offsets), so a host's own jsdom
  test can mount a `Workspace` and step its row.

### Fixed

- A workspace with no root template draws its panels: its row starts with no slot, and the row was drawn at NaN
  from then on, blank even once panels were added.
- Every `<Panel>` survives Reduce Motion being turned on or off under `MotionConfig` (a hook was called
  conditionally and React lost the panel's content).
- A second `useProvidePanels` on an attached workspace no longer replaces the attached row's panel list.
- Tab and Shift+Tab reach the buttons of a dialog or popover opened from a panel.
- A restored panel keeps its saved width under `tuning.shrinkUnfocused`.
- The View Size menu's label draws in the theme's secondary text color under MUI 9.
- A tile capture asked of a panel that is faded or hidden, as a panel still fading in is, waits for the panel to show
  (looking every 50 ms, up to 2 s) and is taken then; it was dropped with no sign, so a host kept a timed retry. A
  panel still faded after 2 s keeps its last picture, as before, and `evict` ends the wait.
- `addPanel` while the attached workspace is loading (`status === 'loading'`) waits and is applied once it is ready,
  exactly as the same call after ready: the panel opens, where before it was replayed as a declaration, so a panel the
  person had closed before stayed closed with no signal. Its state reads `pending` meanwhile. An `addPanel` before the
  workspace is attached is still a declaration.

### Removed (breaking)

- The old row and everything that parked for room. Removed settings, from the types, `PANEL_SETTINGS_CATALOG`, the
  resolver and DESIGN.md: `overflow` (and the `Overflow` type), `hideStickiness` (every hide holds until shown, as
  'sticky' did), `capacityReturn`, `revealOnScroll`, `resize` (and `PanelSizeBox`'s `reveal`), `tuning.gestureLockMs`,
  `tuning.returnTieBreak`, `tuning.dropTieBreak` and `tuning.slide.glideEase` (and the `GlideEase` type). A layer,
  `createWorkspace({ tuning })` or `configureTuning` that still passes one is not refused: in development it logs one
  `console.warn` per key and the value is ignored; a saved instance layer drops it with an `invalid-saved-setting`
  note. TypeScript callers that name one get a type error.
- `usePanelDots`' `rowNumbers` and `tuning` inputs. `RowNumbers.rowScroll` and `ProvidedPanels.rowScroll` are always
  true, `RowNumbers.parkLiveWidths` is always empty, and `computeRowNumbers`' `fixedItemCount` is ignored.
- `rootStepsAside` and the parking helpers behind it.

### Migration

- Drop any of the removed settings above from templates, layers and `createWorkspace({ tuning })`; development
  builds name each one still passed. Rows that relied on `overflow: 'park'` now scroll; use `tuning.maxLivePanels`
  to cap loaded content.
- Drop `resize` and `reveal`; drop `rowNumbers` and `tuning` from `usePanelDots` calls.
- A host that draws a native view over a panel keeps using `onPanelRect`; it now fires during row scrolls.
- A host that implements `PanelsAPI` itself needs no change: `closedByPerson` is optional; read it as
  `closedByPerson ?? null`.
- Styles that hid off-screen pages can key on `[data-row-slot][inert]`.
- The design of the row is in DESIGN.md, "The row".

## 0.2.0-rc.6

- License: from this release phonux is under the phonux Public License 1.0.0, the Prosperity Public License 3.0.0 with a ninety-day commercial trial in place of thirty days. Noncommercial use stays free, and any company may now use phonux commercially for ninety days, one trial for the whole company, before it needs a paid license. A modified license has no SPDX id, so `package.json` says `SEE LICENSE IN LICENSE`. 0.2.0-rc.3 through rc.5 stay PolyForm Noncommercial 1.0.0.
- A mounted workspace shows its own undo-close toast: after the person closes a panel (the title-bar close, a drag-down close, or a host control calling `close('person')`), a toast says what closed and its Undo puts the panel back at its old place, at its old size and with its state. A close from code raises none. Its words are the new `undoCloseMessage` and `undo` labels, and `UNDO_CLOSE_TOAST_ATTRIBUTE` names its element. A host that shows its own notices passes `undoToast: false`. Before, a closed panel was simply gone unless the host built its own toast over `recentlyClosed`.
- A panel in a row no longer drags up and down by its grab bar: the grab bar drags only sideways, to reorder, and a drag down no longer closes it. A template takes `verticalDrag: true` to turn the drag-down close (judged by `tuning.dragToClose`) and the `previewOut` tile back on for its panels. Delete on the grab bar and the header's close button still close. `DragToClose` outside a row is unchanged.
- A scroll step on a row that parks reaches every panel the dot bar shows. Opens faster than the row could keep up park panels by least recent use, which could leave a run of parked panels between two live ones; a step only brought in panels beyond the live range, so that run (drawn left of the oval) could not be reached. A step now brings in the parked panel beside the oval on that side, using the bar's own rule: a panel parked between live ones waits on the side nearer its place. A panel with `revealOnScroll: 'never'` is passed over, as it has no dot, instead of stopping the step.
- A template takes `touch: true` to handle a mouse as a finger in its panels: while such a panel is in use and the pointer is inside it, a drag scrolls the content under it and coasts on release, scrollbars are hidden and the cursor is a finger dot. The drag never moves the row. Option (Alt), text fields and sliders keep the mouse. Off by default. `touch: 'content'` limits it to the panel's frame, leaving its header and footer to the mouse.
- A step that asks the row to move past its first or last stop, from a wheel, a swipe, an arrow key or the dot bar, gives an iOS-style rubber band: the strip pushes 36 px that way and holds there while the wheel or the finger keeps going, a wheel's momentum tail included, and springs back once no input has come for `tuning.gestureQuietMs` (the push and the return take 0.45 s together), drawn as part of the strip's Web Animations transform, with no offset moved. A step that comes while a glide is still landing bumps as it lands. A row that fits its window bumps when no hidden panel can come in. Reduce Motion skips it. Before, such a step did nothing.
- `tuning.firstPressFocusOnly` (boolean, default false): when on, the press that puts a panel in use only does that: the control it lands on gets no mousedown or click, with a mouse or a touch, and a frame in a panel not in use takes no pointer until the panel is in use. A panel's own header and footer buttons and its grab bar still act on the first press. Off, the first press puts the panel in use and reaches its content in the same press.
- Closed panels no longer stay in memory. With `disableRipple` on MUI's `ButtonBase`, its blur handler queued every focus event on a ripple promise that never resolves, holding each event's target, closed panels and their images included, for the life of the page, enough for Safari to reload it for using too much memory. The default theme now keeps the ripple mounted and hidden (`disableTouchRipple` and a `display: none` ripple), which looks the same.
- A tile picture is taken once when a panel first opens, after its opening motion lands and its images have loaded (or 5 s pass), and again when it parks or closes. A slide, a parked panel coming back, or anything else that moves a panel without changing it takes none. Before, every panel a slide moved was pictured again once the slide landed.
- A size glide (a phone-model change, a window resize that moves the fit cap, a View Size pick) lays each panel out once at its new size and draws the easing size on the compositor: a `transform: scale()` of the panel's box, or under `reveal` a `clip-path: inset()` of content laid out at the larger size, with the height now clipped too. Before, every panel's real width and height were written on each of about 36 frames, so a change that resized every panel at once relaid all their content per frame and stalled. Under the default `resize: 'reflow'` the content now takes its new layout when the glide starts and is drawn stretched until it lands. A hand-dragged width still follows the pointer with the real width.
- The row owns sideways wheel scrolling over panel content: a sideways wheel or Shift+wheel anywhere on the row steps it, is cancelled, and never reaches the content, even over a panel's own horizontal scroller with room to move. Holding Option (Alt) at a gesture's start gives that whole gesture to the content. Vertical wheels are unchanged. Touch drags are unchanged.
- `feedRowWheel(from, deltas)` hands the row a wheel from content that isolates input, such as an Electron `<webview>` or a cross-origin `<iframe>`, and returns whether the row took it.
- A stepping row that overflows centers its whole slots at the first and last rests too, like every rest between them: `rowMarginLeft` and `endPad` are each half the window's leftover past its whole slots, and every stop sits on the one-phone grid from 0. rc.5 ended flush at both edges, which left the whole leftover beside the hidden cut neighbor, so an end rest looked off-center.
- A window resize (maximize, restore, a dragged edge) moves the row with the window: on every resize step its place, scroll and height in the window land in the paint after that step, with no animation, at the phone size it had. Once the window has held still for `tuning.resizeSettleSlides` slide durations (now 1/3, 200 ms at the default slide, was 1.25) the phone size is fitted again, and only a changed phone size glides. rc.5 recentered at once while the phone size followed 0.75 s later; an earlier rc.6 build held the old layout in the resized window for 0.75 s, then slid every panel at once.
- `useRowFrameBand` follows the frames until they have held still for a second after a size change or a window resize, so its band ends where the frames rest. The row's top margin glides after the phone refits, which resizes nothing the hook observed, so a host centering its title and dot bar on the band kept the place it measured mid-glide until the next resize.
- A row resting at its end stays at its end after a resize; it used to settle on whichever stop was nearest in pixels, so a maximize and restore could leave the end.
- `usePhoneFit` returns a `PhoneFitResult`: the phone size plus the measured `containerWidth` and `heightBudget`. Hand those to `useProvidePanels` and `Workspace`. `Workspace` takes `heightBudget`; given, its row's margin and vertical place snap in a commit that changes the window and glide in any other, and panels that fill the row's height read that budget. The phone-size settle is counted on animation frames, so `phonux/testing/row` steps it.
- A drag held at the row's edge where the row cannot scroll further, a row that fits its window included, swaps the nearest hidden panel on that side in, one per slide, as a scroll step does; the dragged panel stays under the pointer and is never parked. When the root is not `crossable` and starts the row, a drag stops at the root's right edge, and the left band starts there instead of at the window's edge.

- `PanelManager.swap(show, hide)` replaces what the row shows in one update: the hides and the shows land in one commit, priced against the row without the hides, so a host's tab change is one motion (leaving panels shrink into their centers, arriving ones grow from theirs, the row re-centers once). `showPanels` runs over it and now resolves with that one answer; before, it hid in one turn and showed in the next, which re-centered the row twice.

### Added

- `PhonuxIcons`: the icons the library draws itself (the grab strip's grip, the empty header's dots, the width control's sizes and Fullscreen) are inline SVGs, and a host replaces any of them with its own React node through the `icons` option, live like `labels`, which `useHost()` also exposes. `@mui/icons-material` is no longer a peer dependency.
- Row mechanics the reference app had built for itself are the library's: `usePanelMaximize`, `toggleMaximize`, `useMaximizedPanel`, `maximizedPanel`, `reportMaximized` and `MAXIMIZED_ATTRIBUTE` (a panel grows from its slot to fill the window through the popover top layer, Escape shrinks it); `stepRow(event, direction)` for a host's own row chord, and a bare ArrowLeft or ArrowRight that lands focus on the panel at the view's edge when the panel in use is off screen; the waits `whenAccepted`, `whenPanel`, `showPanels` and `whenColumnReady` (`WaitOptions`) in place of timer polling; `useRowFrameBand` (`RowFrameBand`) and the chrome sizes `PANEL_BAR_HEIGHT_PX`, `PANEL_FOOTER_ROOM_PX` and `rowFootReserve`; the published DOM attribute names `ROW_SLOT_ATTRIBUTE`, `ROW_ID_ATTRIBUTE`, `ROW_SCROLLER_ATTRIBUTE`, `ROW_STRIP_ATTRIBUTE`, `WORKSPACE_COLUMN_ATTRIBUTE`, `WORKSPACE_CELL_ATTRIBUTE` and `PANEL_ROOT_ATTRIBUTE` with `rowPanelIdOf` and `panelRootOf`; `DragToClose` takes `onDragCancel`, and `usePanelRowDrop` returns `follow`.
- The dot bar handles its own input: `usePanelDots` returns `barProps`, `ovalProps`, `dotProps(id)` and `cursor`. A press that moves drags the oval and one that does not selects its dot; a drag carried past the row's end, or a wheel over the bar on either axis, steps the row one stop per dot. Every parked panel a scroll can bring in has a dot at its place in the row order, the oval sits over the panels on screen and follows each step, and a click on a parked dot steps the row until that panel is drawn. An always-shown root's dot stays in the oval's end slot, and the panels parked between it and the panels on screen wait outside the oval. A bar that unmounts mid-drag releases its claim on the row, and a row whose claim is held marks itself `data-row-held`.
- `addPanel(template, { place })` takes a function that picks where the new panel lands among the panels in view: a slot, what the panel in that slot does ('shift-left', 'shift-right' or 'close'), and optionally how the new panel enters. Without it a panel lands where its `placeOnAdd` says, by default at the far right, the leftmost panel in view leaving when there is no room. New types: `AddPanelOptions`, `PlaceOpen`, `OpenRow`, `OpenPlacement`, `OccupantMove`.
- `PanelSizeControl`: one width control for every resizable panel. A header button shows the panel's own width and opens a View Size menu of the widths that fit (Phone to Ultrawide) and Fullscreen; a pick runs the same size glide as any resize. `Panel` draws it first among a titled, resizable panel's actions; `sizeControl={false}` leaves it to a view that places it in its own toolbar. New labels: `viewSize`, `sizeName`, `fullscreen`, `couldNotResize`, `couldNotFullscreen`.
- A press outside every panel (between panels, or anywhere else on the page) leaves no panel active and moves keyboard focus out of the panel that had it, so keystrokes stop reaching it. With `tuning.shrinkUnfocused` on, the wide panel it leaves rests at one phone, kept in view.

- A scroll step that swaps a hidden panel in the other way from the last swap waits for that swap to land, so scrolling quickly back and forth no longer reverses half-run enters and exits. Steps the same way stay as fast as the input.
- `enterFrom: 'expand'` on a reveal now grows the panel out of the edge on the side it comes in from, mirroring a park's shrink; an open still grows from its center, drawn beneath the whole row so it never paints over the panel sliding out of its slot. A slot present at the row's first render never animates in, so it stays at its resting layer instead of one below it for good.
- `exitTo: 'shrink'` on a park now shrinks the panel into the edge on the side it leaves by, and a close still shrinks it into its center. `expand` is unchanged.
- The row's slots stack by one rule at every scroll speed and in either direction: a slot's z-index is its `layer` tier plus twice its distance in slots from the nearer end of the row, so the stack peaks at the row's middle, and a slot entering or leaving sits one level under its own rank. An entry or an exit at an edge always tucks under its inner neighbor, however many panels a fast scroll has in flight on that edge, and two leaving by one edge keep their row order. Before, a revealed and a parking panel were both raised to one tier, and when a fast scroll had two in flight on one edge the later-mounted one painted over the earlier, so an incoming panel sat over the one before it and an outgoing one over the one after it. `ROW_LAYER_Z` is now `{ BASE: 1, RAISED: 100, DRAGGED: 200 }` (was 1, 2, 3) to leave room for the ranks within each tier; a slot's resting z-index is no longer the bare tier value.

- A press on a resting panel's own header or footer button, or its grab bar, no longer brings back its saved width first, so a close or a size button acts on the panel as drawn.
- `tuning.shrinkUnfocused` (boolean, default false): a panel wider than one phone rests at one phone width while another panel is active and after the person scrolls the row, and goes back to its own width the next time a press or focus lands in it. `PanelWindow.savedSlots` holds that width while it rests, and `PanelSummary.savedSlots` shows it to views, and the workspace file saves it as the panel's `slots`. A launch starts every restored wide panel resting at one phone.
- Column bands: `ColumnOptions.bands` sets what every cell draws above and below its row, as ordered lists of named slots (`ColumnBands`, `ColumnBand`, `ColumnSlot`, `ColumnSlotProps`). `DEFAULT_COLUMN_BANDS` is the link above, the name input and the link below, also exported as `NeighbourAboveSlot`, `WorkspaceNameSlot` and `NeighbourBelowSlot`. `withSlotChanges` replaces (handing the replacement the default as `Default`), hides and adds slots by id, and skips an unknown id with a warning. `columnBandRoom` gives the room the bands need; the library row keeps it clear. `COLUMN_BAND_ATTRIBUTE` and `COLUMN_SLOT_ATTRIBUTE` mark a band and a slot's box.
- `Workspace` takes `bottomPadding`, and `usePhoneFit` a `bottomInset`, for chrome under the row.
- `usePanelSizeGlide()`: inside a `PanelSizeBox` (or the default frame's box), the box's size glide (`PanelSizeGlide`: `from` and `to` sizes) from the commit that starts it until it lands, and null at rest.
- `PanelSizeBox` takes `reveal`: while the box glides, its content is laid out once at the larger of the start and end widths and clipped at the eased box's sides, so a grow resizes it at its start and a shrink at its end rather than on every frame. Content in another process, such as a webview, then lays out twice per glide instead of about 34 times. The height follows the box, and nothing above or below the box is clipped, so a frame's header and footer stay visible.
- The `resize` panel setting (`'reflow'` or `'reveal'`, default `'reflow'`) picks how a panel's content follows a size glide: `'reflow'` lays it out at the eased width on every frame, `'reveal'` is `PanelSizeBox`'s `reveal`.
- A panel added through the `addPanel` of a view's own `useWorkspace()` records that view's panel as its opener: `PanelState.openedBy` is the opener's id, or null for a panel the host opened. It is set once, a drag or a reorder never changes it, and it is saved in the workspace file, so it survives a relaunch; a file saved before it loads with no openers. When a panel closes, the panels it opened take its own opener.
- `PanelManager.familyOf(id)` lists a panel and every panel it opened, directly or through the panels it opened, in row order.
- `WorkspaceColumnHandle.movePanel` takes `{ withFamily: true }` (`MovePanelOptions`) to move a panel together with its family to the end of another workspace's row, keeping who opened whom among them. It is all or nothing: one member the target refuses moves none, and the message names it. `canMovePanel` answers what `movePanel` would, without moving, so a host can offer only the workspaces that can take the whole family. `MovePanelResult` gains `panelIds`, every panel that moved in its new order. A panel moved alone now arrives with no opener, and the panels it opened stay behind under its old opener.
- `MovePanelOptions.leave`: with `withFamily`, members of the family that stay in the source while the rest moves; the panel itself always moves. A moving member whose opener stays takes its nearest moving ancestor as opener, and the all-or-nothing checks cover only what moves.
- `useWorkspaceRow()`: a hook inside a workspace's `wrap` that returns the mounted row's `rowNumbers`, `entries` (`WorkspaceRowEntry`: id, the panel's saved `uid`, and hollow dot), `scroller`, slide values, `maxFitPanels` and the fitted `phoneSize`.
- `tuning.rowTop` (integer px 0 to 400, or null): the room above the row, which the default mount uses for the row's top padding and the phone fit alike. `tuning.phoneHeight` (`'fit'` or `'auto'`): under `phoneFit: 'fit'`, `'auto'` makes the frame as tall as the row's room, never shorter than the fit, and the width still fits.
- A `WorkspaceColumn` cell whose children function returns `undefined` draws the library's own row for that cell; `null` draws nothing.

### Changed

- Every panel in a row resizes through one size box the row draws around it, so a view that draws a bare `Panel` glides like any other. A `PanelSizeBox` inside a row is a plain div that fills that box; outside a row it works as before.

- `slots` and `maxSlots` are documented as whole numbers from 1 to 64, the most slots any panel can have; the doc comments, README and DESIGN.md say so.
- `enterFrom: 'expand'` and `exitTo: 'shrink'` mirror each other around the panel's center point. `expand` scales the panel up from 0, width and height together, where it used to widen from its left edge; its neighbors still part, and the center keeps to where they part. `exitTo: 'shrink'` scales the panel down to its own center point, width and height together, on the `slide` timing. It used to narrow the panel's width toward its left edge with the height unchanged. The neighbors still close up, and the center keeps to the point where they meet, so in a centered row it holds still and the panel never overlaps them. Reduced motion lands the scale at once and keeps the fade. They are also the library's defaults now: `tuning.defaultEnterFrom` defaults to `'expand'` and `tuning.defaultExitTo` to `'shrink'`, so a panel left at `auto` expands in and shrinks out, for a park and a close alike. **Migration:** a host that wants the earlier sideways park and downward close sets both to `'auto'` through `createWorkspace({ tuning })` or `configureTuning`.

### Breaking

- App parts the library carried: `ClosedPagesPanel`, `createClosedPagesTemplate`, `useClosedPages` and their types and `closedPages*` labels; `PanelHeaderMenu` and its types; `Host.history` (`HistoryAPI`), `Host.settings` (`SettingsAPI`) and `ClosedPageEntry`, which `createWorkspace` and `workspace.update` no longer take; `WorkspacePanel`'s search field and its pinned, viewing and hidden headings (`WorkspacePanelEntry.pinned`, `workspaceSearch`, `workspaceNoMatches`, `workspacePinned`, `workspaceViewing` and `workspaceHidden` go with them), so the grid draws its tiles only; the unused `lock` and `unlock` labels. An app keeps its own closed-pages log, menus and search.
- The root has a neutral name: the `historyTitle` label is gone and the seeded root has no default title. Every new panel names its view: there is no `'web'` default.
- The column's neighbor links and name input sit inside a band's slot box instead of being positioned themselves, so a stylesheet that placed them by `top`, `bottom` or a child selector on the cell must place the slot box or replace the slot instead.
- Standalone (no column), `topInset` no longer sets the row's top room: `tuning.rowTop` is the only control for it. In a column the cell's `topInset` still clears its links, as before.
- The MUI and DOM types leave the public API, ahead of 0.2.0 final. `createWorkspace({ theme })` and `createDefaultTheme(mode)` take and return `PhonuxTheme`, a set of CSS colors and a corner unit, and the library builds its styling theme from it. `HeaderButton.sx` and the drag handle's `sx` are a `CssStyle` (plain CSS properties), not MUI `sx`. `panelCornerRadiusPx` takes a `PhonuxTheme`. The root props of `Panel`, `PanelFrame`, `PanelHeader` and `Workspace` are `ElementProps`, not MUI `BoxProps`. The drag handle's `onPointerDown` and `onKeyDown` take `HandlePointerEvent` and `HandleKeyEvent`, which React's events satisfy.
- `PhonuxThemeProvider` draws the row's styling for a hand-rendered row (`mount: false`), in place of an app's own MUI `ThemeProvider`.
- `PhonuxTheme` fields take the shadcn/Tailwind names: `paper` -> `card`, `text` -> `foreground`, `divider` -> `border`, and `radiusUnitPx` -> `radius`, the whole panel corner in px (four of the old units; the default is 16). The mount and `PhonuxThemeProvider` write the fields as CSS custom properties (`--phonux-primary`, `--phonux-background`, `--phonux-foreground`, `--phonux-card`, `--phonux-border`, `--phonux-radius`) at zero specificity on `:root`, and the styling theme's palette and corner read them, so a stylesheet rule restyles the mount without a new theme. **Migration:** rename the four fields, and multiply a `radiusUnitPx` value by four. A view that read `theme.palette.*` as a literal color now gets a `var(--phonux-*)` string.
- Pinning moved out of the library: the app owns it now. Removed are the `pinning` and `pinningWhenNotLive` panel settings, the `pin()` and `unpin()` handle methods and the `pinned` and `deferredPin` fields of `PanelState`, the `usePanelPinned` hook, the `Pinning`, `PinHalf`, `PinWhenNotLive`, `PinningWhenNotLive`, `DeferredPin` and `PinResult` types, and the `pin`, `unpin`, `pinFailed`, `unpinFailed` and `move` labels. A panel no longer reads as pinned by sitting left of the root, so `tuning.maxLivePanels` counts every parkable panel and `ConfigureResult` has no `shown` field. A `configure` of `parkable` on a panel that is not live is always refused, as it was under the default `pinningWhenNotLive`. A saved row that still holds the removed settings loads: they are dropped with an `invalid-saved-setting` note, and a panel saved left of the root stays there.

### Fixed

- A panel's header stays on screen when its frame fills the row's height. The row keeps the header's room, 40 px, above its frames, as it keeps the footer's below, and the phone fit prices the height from it; a `topPadding` or `topInset` under 40 is raised to 40. An explicit `tuning.rowTop` is taken as given and never raised, so a value under 40 can push headers off the top of the screen. On a 402 x 714 phone the header sat 24 px above the screen's top.
- The phone fit never draws a panel taller than the row. A row too short for the minimum phone keeps the minimum width and cuts the height to the row, where the frame used to run past the row's bottom, which never scrolls vertically.
- A touch on the grab bar never moves the panel, also on a page that cannot scroll vertically. There the browser sends no `pointercancel`, and the panel followed the finger down.
- The column's links and workspace name input sit inside the device's safe areas, as the row does, so on a page with `viewport-fit=cover` they clear the notch and the home bar.

## 0.2.0-rc.5

- Closing a panel when the row then fits, or shortens past where it is scrolled, glides the row home with the close. Before, the browser clamped the scroll: closing the last panel faded it and then snapped the row over, and closing the one before it made the last panel lurch. The settle now rides the slide's in-out curve (`slide.ease`) whenever the slots slid in the same change; a settle after a window resize alone keeps `glideEase`.
- A stepping row that overflows rests on one stop per phone-width step again, so a panel of N slots takes N steps to pass. The first and last stops sit flush to the window edges with no empty space after the strip (`endPad` is 0, and `rowMarginLeft` is 0). The stops between them center the slots they show, and those steps are exactly one phone width. rc.4 rested every stop flush left, so the shown panels sat off-center.
- A scroll asked for while a resize holds the row (a host that clears the resize mark and calls `scrollTo` in the same tick) is kept and runs once the resize settles, where it used to be dropped without a note. A drag still drops one.
- A panel's box is reported while it moves: `usePanelSliding()` and the `onPanelRect` input give each panel's rect during a slide, a drag, a resize and a row scroll, and one `settled` report at rest. A slide now fires a capture before it starts, under the default snapshot policy, so a host that passes a capture trigger sees one more capture per slide.

### Added

- `WorkspacePanel` is a ready-made panel view (`definePanel({ id, view: WorkspacePanel })`) that lists the workspace's panels as a grid of tiles under a search field, grouped as pinned, viewing and hidden. Activating a tile shows that panel, or calls the host's `onActivate`. `tileSize` (`small`, `medium` or `large`, default `medium`) and `tileCounts` set how many tiles a row holds; a count that is not a positive integer throws `RangeError`. A tile spans as many columns as its panel's slots, its picture comes from the host's snapshots and falls back to its `placeholder`, and the panel draws structure only: the host sets padding, gaps and type through `className` or a wrapper. Its text comes from the new `workspace*` labels. New types: `WorkspacePanelProps`, `WorkspacePanelEntry`, `WorkspaceTileSize` and `WorkspaceTileCounts`.
- `WorkspacePanel` takes the host's own tiles through `entries`, draws the host's `header` above the search field, and makes the tiles draggable when the host passes `onReorder` (called with every entry's id in the new order after a tile is dropped on another) or `onTrash`. `WorkspaceTrash` is the host's drop target for a tile, placed inside the panel (for example in its header); a tile dropped on it reports through `onTrash`.
- `WorkspacePanel` renders its tiles into a host's `DndContext` when one encloses it, instead of opening a second one, so a tile drag reaches the host's drop targets and the host's `onDragEnd` sees the tile. Without a host context it is unchanged.
- A `WorkspacePanelEntry` takes an optional `icon`, drawn before the tile's title in the caption row. A tile with no icon renders no icon slot.
- `WorkspacePanel` announces a tile drag through the host's `pickedUp`, `dropped` and `dragCancelled` labels inside a host context as well as outside one.
- `ClosedPagesPanel` shows the closed pages as a searchable list grouped by the day they closed, newest first; choosing a row touches its entry and calls `onReopen`. `useClosedPages({ storage, limit })` gives the `ClosedPagesList` it reads, backed by the host's `ClosedPagesStorage` (read once on mount, the whole list written after each change; a `limit` that is not a positive integer throws `RangeError`), and `createClosedPagesTemplate` builds a panel template around it. Its text comes from the new `closedPages*` labels.
- `PanelHeaderMenu` draws a panel's built-in header controls for the header slot: a move menu whose one entry pins or unpins the panel (shown when the panel is movable or pinned) and an X that closes it (shown when it is closable). A refused pin or unpin is announced through the workspace's live region. It takes no props and draws nothing outside a panel row. The `move` and `close` labels name its buttons.
- `createTileCapture({ rasterise, storage?, maxPictures?, maxBytes? })` builds a tile-picture controller: a `CaptureRegistry` for panels, a `CaptureTrigger` for the host's park, close and evict moments, and the `SnapshotsAPI` a `HostProvider` reads, with `restore(liveIds)` to reload kept pictures after a relaunch. The host supplies the rasterizer (`TileRasteriser`, never called for a faded or hidden panel) and, optionally, where pictures are kept (`TilePictureStorage`, holding `TilePictureRecord`s); a failed write counts as a picture not kept, and the oldest-touched pictures go first past either cap. `useRecaptureOnSettle(trigger, { open, liveIds, settleMs? })` pictures every live panel when `open` turns on and once more after the document stops scrolling.
- `edgeHold` is a per-panel setting, `'off'` by default: `'left'` keeps the panel at the row's left edge and `'right'` at its right while the other panels slide under it. `'both'` keeps the panel in the strip and sticks it at whichever edge the scroll takes it past. Any number of panels may hold an edge; when scroll pins two to the same edge they stack in row order, a gap apart, with the outermost nearest the window edge. A held panel that cannot fit beside the others, or sits in a row that does not scroll, lets go and scrolls normally. `RowNumbers` gains `held`, `stuck`, `leftInset`, `rightInset`, `stripStart` and `stripWindow`.
- `usePanelPresence()` tells a view why it is or is not drawn: `{ shown, reason }`, where `reason` is `shown`, `exiting` (drawn and leaving), `closing`, `parked` or `scrolledAway`. It is read-only and re-renders the view only when the reason changes; outside a row the reason is `shown`.
- A horizontal finger drag on the row steps it as the wheel does: each phone width of travel is one step, and a finger moving left steps the row right. A touch that starts vertical is left to the page for the whole touch, the row's overflow stays hidden, and the listeners never cancel the touch.

### Fixed

- Adding or removing a workspace above the current one no longer slides the column: the current workspace stays in view and the track jumps to its new index. Before, the column jumped to the new workspace and glided back a full screen.
- The default theme's transition reset no longer stops the workspace column's slide: `createDefaultTheme` skips the column's own slide element, so the column glides between workspaces under the default theme as it does without it.
- A panel's slide and rect events are built with its element's own window's `CustomEvent`. Where the global one is another realm's, the element refused the event and mounting a panel threw; this is a regression fix for the rect events (#475).

### Changed

- Closing the header menu returns focus to its move button, and that focus no longer snaps the row onto the panel. A Pin or Unpin from the menu is kept from scrolling the row.

- A touch on a drag-to-close grab bar no longer drags the panel, so a touch always scrolls the page and never closes the panel. Before, a touch that held for 250 ms could drag it. A mouse or pen drag is unchanged.
- The Workspace row sits inside the device's top and bottom safe areas: it takes `env(safe-area-inset-top)` as a margin and shrinks its height by both insets, so its measured height leaves them out. The insets are 0 unless the page's viewport meta sets `viewport-fit=cover`; the side insets are not applied.
- A panel dismissed downward travels to the bottom of the visual viewport, so it leaves the screen while a pinch or an on-screen keyboard has shrunk what is visible.

## 0.2.0-rc.4

### Breaking

- The workspace column no longer listens for bare ArrowUp/ArrowDown. The column binds no key: `column.step('up' | 'down')` is the one way a key moves it, and an app binds its own (phonux-app uses Option+Up/Down). **Migration:** a host that relied on bare arrows binds a key to `step`, applying `arrowKeyBelongsElsewhere` (or its own guard) first.
- A panel's `size` is derived, never stored: `PanelWindow.size` and `sizeOfSlots` are removed, and `applyTemplate`, `setSlots` and a settings reset no longer write one. `PanelSummary.size` stays and is the size the row draws the slot at (its drawn width and height), so it is always present in a row. `PanelRowEntry` has no `size`. **Migration:** a hand-built `PanelWindow` drops `size`; a saved workspace never held one, and one that is handed an entry carrying it ignores it.
- `PanelSlotValue.slotRange` is removed (nothing read it). `maxSlots` is exposed through `usePanelCapabilities()` for views and `PanelSummary.maxSlots` for hosts. `pinned` has one source, `isPinned`: the slot's own flag followed a left-of-root formula and disagreed with `PanelState.pinned` under a `pinning` that reads by `parkable`.

- A saved workspace no longer carries a panel's counter id, so reopening a workspace rewrites nothing: counter ids restart at 1 each launch, and a file that held them
  changed every panel's saved bytes at the first save after a relaunch even though nothing had changed. `WorkspacePanelState.id` is optional and never written; an entry's
  `anchor.panel`, `overrides.anchor.panel` and the file's `scroll.panel` name another panel by its `uid` (its `key` for an entry with no uid), and the host's root column keeps its id.
  A file that still holds counter ids restores as before: `id` is read as one more name an anchor may use and the next save drops it. **Migration:** a host that reads `id`
  from a saved entry reads `uid` or `key`; a library at 0.1.0 reads a file this version writes as invalid, because its guard requires `id`.
- `PanelFrame` no longer styles the content it holds: the 12px inset, the scrollbar gutter and the `::-webkit-scrollbar` rules are gone, so the view owns its padding and scrolling. The scroller recipe is removed (see Removed). **Migration:** a view that scrolls writes its own padding and scrollbar rules in its `sx` on its own scroller. `panelFrameBareSx` is an empty deprecated object; delete the spread. `panelFrameBareSx`, `PANEL_CORNER_RADIUS_UNITS` and `panelCornerRadiusPx` stay exported.
- Eighteen per-panel settings are removed from `PanelSettings`, `ResolvedPanelSettings`, `ViewPatch`, `InstancePatch`, `SettingsPatch`, `LIBRARY_PANEL_DEFAULTS` and `PANEL_SETTINGS_CATALOG`, so the 1.0 freeze covers only settings a panel author can use: `hideWhenLast`, `returnPriority`, `evictionRank`, `evictionOrder`, `scrollOnDrag`, `viewState`, `keepMounted`, `frame`, `placeOnReturn`, `placeFallback`, `undoPlacement`, `closeExit`, `animated`, `persist`, `rememberLayout`, `undoWindowMs`, `reportClose` and `snapshot`. Every panel behaves as each did at its default, except `evictionOrder`, which is least recently touched (DESIGN.md, "Settings this version removed"). **Migration:** delete the key from the template. A template that still sets one is told once in development (`console.error`, naming the key) and the value is ignored; the next rc refuses it with `invalid-settings`. A saved file that holds one in a panel's instance layer still loads: the key is dropped with an `invalid-saved-setting` note. Coupling rules C3 and C6 went with their settings; `SettingConflict.rule` is `'C1' | 'C2' | 'C4' | 'C5'`, and the `park-lever-inert` note covers only `capacityReturn`.
- `draggable` and `placeable` are one setting, `movable` (default from `parkable`, so false on the root until a layer sets it), and `closable`, `movable` and `resizable` limit only a person's gestures: the drag-down close and close button, the reorder drag and a drop at a placement, the resize grabbers. The developer's own `close()`, `move()`, `place()`, `setSlots()` and a pin with a placement succeed whatever they say; the root still cannot be closed, and `place()`, `pin()` and `unpin()` on it answer `root-fixed` because it cannot be anchored to itself, but `move()` reorders it whatever its `movable` says (that flag, false until a layer sets it, gates only the person's drag of the root), and `maxSlots` still clamps. The refusals `not-draggable` and `not-placeable` are one, `not-movable`, and a person's gesture is what raises `not-closable`, `not-movable` and `not-resizable`. `usePanelCapabilities()` returns `closable`, `movable`, `resizable` and `maxSlots`. `PanelSummary.locked` and `PanelWindow.locked` are removed (a panel is unclosable when `closable` is false), and so are `usePanelReorderEligible` (read `usePanelCapabilities().movable`) and `usePanelCloseEligible` (read `usePanelCapabilities().closable`, which is also false for an always-shown column). **Migration:** rename `draggable` and `placeable` to `movable` in templates (one that still names either throws `invalid-settings` naming `movable`), and call `close('person')`, `move(by, 'person')`, `place(value, 'person')` or `setSlots(n, 'person')` where a refusal for a person's gesture is wanted. A saved instance layer that holds `draggable` and `placeable` with the same value loads as `movable`, and any other combination drops the key; both with an `invalid-saved-setting` note.
- `PanelRefusal` gains `root-fixed`: `place()`, `pin()` and `unpin()` on the root answer it, whatever the root's `movable` says, where they answered `not-movable` (which now means only that a person's gesture was refused by `movable`). A live `configure` patch that names `draggable` or `placeable` throws `invalid-settings` naming `movable`, as a template does. **Migration:** a host that tests for `not-movable` on the root reads `root-fixed`.
- `usePanelHidden` is removed: a parked view always unmounts, so a view is never mounted and hidden. **Migration:** delete the call.
- `resolvePanelSettings`, `mergePatch`, `PanelSettingsLayers` and `ResolveOptions` are no longer exported from the package; no 0.1.0 name was among them.
- The tier family is gone; a panel's width is its slot count. Removed: the `formFactor` and `formFactors` settings (a template that sets either
  throws `invalid-settings`), both `setFormFactor` verbs (the handle's and `PanelsAPI`'s), `PanelSummary.formFactor`, `PanelState.formFactor`,
  `PanelSize.formFactor`, `CreatePanelOptions.formFactor`, `ViewPatch.formFactor`, `PanelUserLayer.formFactor`, the `FormFactor` type, `TIER_SIZES`,
  and `usePanelCapabilities().formFactors`. **Migration:** phone is `slots: 1`, tablet `slots: 2`, desktop every visible slot (`maxSlots` is the cap, default
  every slot that fits); `setFormFactor(id, 'tablet')` is `setSlots(id, 2)`; `formFactors: ['phone']` is `maxSlots: 1`; `usePanelCapabilities()` returns `maxSlots`.
  `slots` is now a plain default of 1 and `maxSlots` of every visible slot. The refusal code `tier-not-allowed` is `slots-above-max`: lowering `maxSlots` below the
  panel's slots, or pinning a panel wider than one slot into a fixed column. `CreatePanelOptions` and `ViewPatch` take `slots`.
  A saved file from an older library still loads: a top-level `formFactor` on an entry and `overrides.formFactor` read as that tier's slot count (`slots` wins when both are
  there). A file this version writes holds `slots` only for a panel wider than one slot and never a `formFactor`. `panelWidthOf` and the row price an entry with no `slots` as one phone width.
- `registerView`, `resolveView`, `ViewComponent` and `ViewProps` are removed from `phonux`, and a row is always fed by a workspace.
  A plain component becomes a template: `definePanel({ id, view })` with `createWorkspace({ templates })`, or
  `workspace.registerTemplate`. A `view` key no template of the row's workspace answers to still renders the unregistered-view placeholder.
  `PanelRow`'s `workspace` prop is required, and `PanelsInput.workspace` is required with it. `PanelsInput` loses the members only a row
  without a workspace read: `rootId`, `initialEntries`, `storage`, `templates`, `declared`, `workspaceDefaults` and `tuning` now come from
  `createWorkspace` (`root`, `storage`, `templates`, `addPanel`, `defaults`, `tuning`). The `template-collision` error code is gone with the
  registry it guarded. The components (`PanelRow`, `Workspace`, `HostProvider`) stay public, always with a workspace. The deprecated Host-bag verbs
  and `CreatePanelOptions` stay until their own removal.
- A panel carries no tuning; row-wide knobs live on the workspace. Removed: `PanelTuning`, `ResolvedPanelTuning`, `PanelSettings.tuning`, `ResolvedPanelSettings.tuning`, the `tuning` prop of `Workspace` and `PanelRow`, the instance and template doors of `tuning.dragToClose`, `tuning.slide`, `tuning.hopFraction` and `tuning.edgeScroll` (their scope is `'workspace'`, and the `'panel or workspace'` scope is gone), and these constants-now members: `dragToClose.directionLockPx`, `restMs`, `velocityWindowMs`, `snapBack`, and `chrome.slideMs`, `slidePx`, `graceMs`, `headerGapPx`, `grabPillWidthPx`, `grabPillHeightPx`, `headerInsetPx`, `footerPadXPx`, `footerPadYPx`. `usePanelTuning()` returns the workspace values (`rowGap`, `dragToClose`, `slide`, `hopFraction`, `edgeScroll`) without `chrome`, `usePanelDots` takes the workspace `tuning`, and `PanelFooter` takes `sx`. **Migration:** set the value with `createWorkspace({ tuning })` or `configureTuning`; pass `workspace={workspace}` to `Workspace` instead of `tuning={provided.tuning}`, and drop `tuning` from `PanelRow`; restyle the header gap, the header inset and the footer padding through the `sx` of `PanelFrame` or `PanelFooter`. A template that carries `tuning` throws `invalid-settings`; a saved panel layer that carries `tuning` loads with an `invalid-saved-setting` note and the key is ignored.

### Removed

- `'free'` as a value of `tuning.rowGesture`, which is now `'step' | 'off'`: a row has one way to scroll. `configureTuning({ rowGesture: 'free' })`
  throws `invalid-settings`, as any value outside the set does; in `WorkspaceOptions.tuning` the value is refused and the default `'step'` stands.
  **Migration:** drop the key, or set `'step'`; use `'off'` for a row that no wheel or key moves.
- `panelFrameScrollSx`: the scroller recipe with the 12px inset and the 8px classic scrollbar. A view that scrolls writes its own
  padding and `::-webkit-scrollbar` rules on its scroller; `panelFrameBareSx` stays as the deprecated no-op.

### Fixed

- A grab-handle drag cancelled by Escape or a `pointercancel` now springs the panel's vertical offset back to rest too. It sprang only the horizontal offset and the row's scroll, so a panel dragged up or down stayed lifted (at `translateY(-90px)`, for example) until its next gesture.
- The workspace's status region is a 1px clipped box. It was sized 100% by 100% (a bare `1` in `sx` is a percentage), so inside a host's scrolling container it added a screenful of scrollable area and drew a native scrollbar.
- A stepping row at rest draws only whole slots: the neighbor the window edge cuts is no longer drawn, however much of it shows (with four phone slots fitting, a 60 px sliver of the fifth showed). A panel wider than a phone may still show partly, and a slot crossing an edge while the row glides or a drag holds it keeps drawing until the row rests.
- `PanelFrame`'s 1 px edge now stays visible around the rounded corners. Opaque full-bleed content (a photo, a web view) painted over the ring along each corner arc, so the border faded out at the corners. The frame's content box now takes the frame's own radius (`border-radius: inherit`) and clips what it holds, so it follows the radius however that is set: the theme, an inline style, a stylesheet rule or an animation. A view that sets its own `borderRadius` or `overflow` in the frame's `sx` still wins. No export changes.
- A panel resize that grows a row past the window no longer snaps the centering margin, which jumped every panel by the whole margin in one frame. The margin snaps while the row has stops, and such a grow adds its stops in the same render that moves the margin. The margin now glides with the shared slide when a panel's width changes under an unchanged window, or while a width is held (`usePanelResizing`). A window resize keeps the snap. After a held-width release that moves the margin, the settle onto the nearest stop starts when the slide ends, so the scroll and the margin do not move the panels together. Any ask to move the row during that wait (a wheel, key, dot or press, even one the row refuses at an end) or any scroll of it decides where it rests, and the settle is skipped.
- `WorkspaceColumn` lands on the saved workspace without a slide when it is drawn before the saved list is read; it glides from the first move after that.
- A stepping row's last stop rests with the last panel one row gap from the window edge, not behind a blank stretch. The room after the strip was the last whole-panel group's even margin, so at a 2240 px window a row ending in a phone stopped with about 909 px of blank space after it. `RowNumbers.endPad` is now always 0 and the end space is the row gap wide. The stops below the last are unchanged; the last stop is the strip's new end, so grid stops that lay past it are dropped.
- A panel dragged sideways and dropped into a new slot glides into it from where it was released, with Reduce Motion off, instead of jumping a slot-width in one frame. Reduce Motion still lands it at once, and a release that hops nowhere still springs home.
- Opening a workspace that has a root template no longer saves once with nothing changed: the restore baseline now includes the root's key and slot count, as the save does.
- The panel header's title follows the theme's text color, so it reads on a light theme. The dark default is unchanged.
- Behavior change: a step over a row moves one phone width per event, also onto a wide panel. Before, a wide panel took a step of its whole width or half. Walking a 1280 px window across a five-slot desktop panel and then two phones: 4 events of 812, 1218, 406, 406 before; 7 events of 406 after. A row of phones is unchanged. Every stop a row rests on is on that one-phone grid, so a drag release or a resize settle no longer leaves a half step: the next step is a whole phone width. The whole-panel stops are gone; a wide panel centers only where the grid holds the centered position.
- A vertical wheel over a panel row no longer moves the row up off its workspace: the row's own overflow is `overflowY: hidden`. A panel's inner scroller still scrolls.
- A leftward drag no longer flicks the panel it replaces to the window edge. The drop moved that panel's DOM node, which reset what it hosts; no panel node moves in a reorder now.
- After a reorder, Tab and Shift+Tab walk the panels in the order they are drawn, not the order they opened, also out of an iframe that ends or starts a panel.
- A panel present at mount no longer slides from the preferred phone size to the fitted one when the container is first measured: the measuring commit snaps its moves and its size box.
- The drag-to-close box and its release, close and edge scroll honor MotionConfig `reducedMotion: "always"` as well as the system's Reduce Motion query. `never` does not turn off the system query.
- A step from a panel as wide as the window now slides it to show its right part beside the next whole panel, instead of jumping to the next panel and dropping the wide one.
- A closed panel's `useViewState` is kept for the undo window again. The row held the state by the row's own id while `recentlyClosed` carries the key, so a panel with a key unlike its row id came back from Undo with empty state; both sides now use the key.
- A panel added with `addPanel` and no title of its own now gets `labels.panelTitle(id)`, the same default the Host-bag `create` gave, whether it is added before or after the workspace mounts.
- A trackpad swipe on a stepping row is one step. Its deltas ramp up before they fade, and every rising event after the 60 ms
  lock used to step again, so one swipe ran through several stops and a wide panel skipped its 1, 2, 3 slot sizes. After a step
  an event steps again only on a reversal, or when it is 1.5 times, and at least 4 units above, the smallest delta seen since the
  deltas fell (a new swipe in the tail). A plateau of equal deltas no longer steps repeatedly: a held mouse wheel is one step per gesture.
- A click on a header dot glides along the workspace's `slide` (its duration and `glideEase`), not the library default.
- The settle after an edge-scroll drag glides along the workspace's `slide.glideEase`.

### Changed

- A new panel, or one shown from parked, now parks the panel touched longest ago when the row is full, where it used to park the one farthest from it. A panel is touched when it is created, shown again, or focused or pressed in the row, and a tie goes to the panel nearer the start of the row. Pinned panels, the panel just opened and fixed columns are still never parked for room. Touch times are not saved, so a restored row starts tied and the row order decides until a panel is touched. A park the window forces (a capacity drop or a resize) is unchanged. The removed `evictionOrder` setting is now fixed at `least-recently-touched`.
- The default slide (`tuning.slide`) is 0.6 s eased in and out (`[0.4, 0, 0.2, 1]`), up from 0.4 s eased out (`[0.2, 0, 0, 1]`). A resize rides it, and the old ease-out covered half a grow or shrink in its first 90 ms, so a resize read as a snap. Enters, exits and the row's scroll glide take the new timing too. **Migration:** a host that wants the old feel sets `tuning.slide` to `{ durationSec: 0.4, ease: [0.2, 0, 0, 1] }`.
- The panel footer floats below the frame, as the header floats above it: it takes no panel height, and the frame keeps its phone size with or without a footer. `PanelFrame` draws it as a sibling, not a child. The footer API is unchanged; a parent of a footered panel must be `position: relative`.
- The header and footer are 36px tall in every theme; the row reserves 40px under the frames (the footer's 4px offset plus 36), and the phone-fit height budget subtracts the same reserve. A row with a smaller gap now leaves `max(rowGap, 40)` under the frames, where it left `rowGap`. A footer is no longer clipped by the row's bottom edge.
- The grab handle is a grip icon left of the panel title in the header, and the bar below the header is gone; it is still the one focusable handle named by the title, with the same drag, reorder keys and Delete.
- Shrink and Hide modes are removed and Off is the only edge mode: `tuning.shrinkOutOfView` values `'visible'` and `'hidden'` warn once each and act as `'off'` (the next rc refuses them), and the setting is kept only for the warning. It leaves `PANEL_SETTINGS_CATALOG` and `ResolvedWorkspaceTuning`; `RowNumbers` loses `stopShrinks`, `stopFirsts`, `drawnWidths`, `drawnOffsets`, `hideOutside`, `atStop` and `showPartial`, and `computeRowNumbers` its `shrink` and `atFirst` inputs.
- The undocumented `window.__panelsApiForTests`, which the panels hook set in a test build, is gone. A test that needs the row uses `renderWorkspace` from
  `phonux/testing/row`; a host's own tests expose the API they need themselves.
- Names and keys for assistive technology. The row is a `region` named `labels.row` ("Panels") and each panel a `group` named with its title and
  place ("Notes, 2 of 4"). A drag says "Picked up Notes" and "Dropped Notes", not "draggable item" and an id. The grab strip of a panel that can
  move or close is a focusable button named for the panel, and the name follows a title change at once: ArrowLeft and ArrowRight move the panel one slot, Delete closes it, and the Workspace's one polite live
  region says what happened ("Moved Notes right", "Notes cannot move right", "Closed Notes"). `DragHandleProps` gains `role`, `tabIndex`,
  `aria-label`, `aria-keyshortcuts` and `onKeyDown`, and `ReorderHandle` gains `onStep`; `usePanelDragProps()` fills both. New `PhonuxLabels` keys:
  `row`, `panelPosition`, `grabStrip`, `pickedUp`, `dropped`, `dragCancelled`, `moved`, `cannotMove` and `closed`.
- The row's arrow keys share the column's guard: a key now also stays with the row when focus is in a widget that uses the arrows (a slider, a
  tab list, a listbox), a modal dialog is open, a drag is in progress or an IME is composing. A held key still repeats its step.
- Inside a row, `Panel`, `PanelFrame` and `PanelSizeBox` take an omitted `size` from the slot's drawn size, which includes the row's tuned gap, so a two-slot
  panel's size box is as wide as its slot at any `tuning.rowGap`. `PanelSizeBox` accepts `width` and `height` as optional. Outside a row an omitted size is the phone size, as before.
- A view may lock its own panel: `handle.configure({ closable: false })` from the view makes the panel not closable at once, and `null` removes the lock. A view still cannot ask for `closable: true`, and the root still answers `settings-conflict` to it. The lock is saved as before. `ViewPatch` gains `closable`.
- A panel has one public id, its key. A template panel's `panel.id` was the row's counter (`3`) while `handle.id`, `PanelState.id` and `usePanelState` used the key (`web~3`), so an id from one place failed silently in another. Now `panel.id`, `PanelSummary.id` (`panelList`, `recentlyClosed`), every `PanelsAPI` verb, `useActivePanel` (its value and its setter), the id the snapshot trigger is given and `tuning.initialScroll.panel` all use the key. A hand-built entry's key is its id, so a view that never used templates sees no change. **Migration:** a view that held `panel.id` and passed it to a handle, manager or `usePanelState` needs nothing; one that stored the counter id (saved, or in a `viewId` for pictures) stores the key instead.
- `handle.move(by, source?)` takes a signed slot count in place of `'left'` or `'right'`: `handle.move(-3, 'person')` is one gated call that crosses up to three
  slots to the left, stops at an end or a panel that cannot be crossed, and answers `changed: true` when at least one slot was crossed. A drag over several
  neighbors is one call, where the loop of raw `panels.move` calls was needed before. Pass `1` or `-1` where `'right'` or `'left'` was passed.
  `usePanelPinned()` now reads `PanelState.pinned`, so it agrees with `handle.getState().pinned` (and with `pin()` and `unpin()`).
- `tuning.shrinkOutOfView: 'off'` (the default) now shows the neighbor of a stop cut off by the window edge, at its full size. Before, a stepping row faded that
  neighbor out, so Off looked like Hide at rest. A panel is inert only when the window does not reach it, and a click or focus in the cut-off neighbor
  settles the row onto a stop afterwards. `'visible'` and `'hidden'` are unchanged. `RowNumbers` gains `showPartial`.
- The gap between a panel's header and its frame is 4 px, down from 24 px, and the grab handle stays 24 px wide and tall.
- `PanelFooter` is bare, like the header: no border, shadow or background, and the header's height, where it was a bordered box a little shorter. **Migration:** delete any `sx` that flattens it.

### Deprecated

- `GAP` (16 whatever the gap is tuned to), `panelWidthOf`, `reorderStepsForOffset`, `computeRowLayout`, `computeRowNumbers` and `DRAG_CLOSE` carry `@deprecated`, each naming what to use
  (`usePanelTuning().rowGap`, `LIBRARY_TUNING_DEFAULTS`, `usePanelReorderSteps()`, `usePanelDragProps()` and `useProvidePanels(...).rowNumbers`). They keep working. `PANEL_TRANSITION` stays.
- The row's counter id as a panel id. `PanelsAPI` verbs, `useActivePanel`'s setter and `tuning.initialScroll.panel` still accept the counter id a view held before keys were the only id, with one development warning per id naming the key; it stops resolving in 0.3.0.
- `useHost().panels.create`, `activate`, `move`, `setSlots`, `reanchor` and `close`. They keep working, with one development warning per verb naming the replacement on `useWorkspace()` (a panel's handle, or `addPanel` for create); they are removed in a later release. `panelList`, `maxFitPanels`, `recentlyClosed`, `undoClose` and `clearAll` stay. A view is now given only those `PanelsAPI` members as `useHost().panels`, not the row's own (`entries`, `rowNumbers`, `tuning` and the rest).

### Added

- `isWorkspaceState` is exported from the package entry point, so a host can check an imported workspace file with the same guard the library applies to saved state.
- `usePanelRowDrop()` lets a view drag a panel into the row from outside it, such as a Workspace or History tile. `begin(id, source?)` returns false for a panel that is closed, still being added, the row's root, or (for a person) not `movable`; `update(clientX)` parts the neighbors by the hop rule the header drag uses and scrolls the row at its edges; `end()` answers a `PanelResult` and `cancel()` restores the row. A parked or hidden panel shows a gap its own width at the place it would land, and `end()` places and shows it in one update.
- Every panel can pick its own entrance and exit, and a workspace can set the default for all of them. `enterFrom` gains `top`, `bottom`, `fade` and `expand` beside `auto`, `left`, `right` and `anchor`: `top` and `bottom` slide in from that side, `fade` fades in where the panel rests, and `expand` grows the panel's width out of the gap at its slot while its neighbors part to make room. `exitTo` is a setting again, with `auto`, `left`, `right`, `top`, `bottom`, `fade` and `shrink` (the width collapses into the gap and the neighbors close up), and one value governs a park and a close alike. `WorkspaceTuning` gains `defaultEnterFrom` and `defaultExitTo`, set through `createWorkspace({ tuning })` or `configureTuning`: a panel whose own value is `auto` takes the workspace's. The new types are `EnterFrom` and `ExitTo`. Every style takes the workspace's `slide` timing (the `auto` close keeps `slide.closeExitSeconds` and `slide.closeExitEase`), honors reduced motion as the slide does, and is read at the next enter or exit, so one in progress keeps its style. An expanding or shrinking panel is clipped at its full width rather than squashed. Every default is `auto`, which behaves as before: a park leaves sideways and a close leaves downward. **Migration:** none. A template that still set `exitTo` to `left` or `right` was told the setting was removed and had it ignored; that value is honored again.
- `WorkspaceColumnHandle.movePanel(from, panelId, to)` moves one panel from its workspace to the end of another workspace's row in the same column, and answers `MovePanelResult`: the target workspace, its index and the panel's id there (enough to `scrollTo` it), or a refusal code and a sentence. The panel keeps its template, params, url, title, size and `uid`; the target saves it and the source stops saving it. The current workspace does not change. It refuses the root panel (`root-fixed`), an always-shown column, a panel whose `movable` is false and a code-declared panel that would return at the next launch (`not-movable`), an unknown panel, a template the target lacks (`unknown-panel`), an unknown workspace or the same one twice, a target at the template's instance limit or holding the id (`instance-limit`), a workspace not yet drawn or loaded (`not-attached`, `not-ready`) and a disposed column (`disposed`). `useViewState` values are per workspace and do not move, `hostData` is built afresh by the target, and a parked panel arrives live. **Migration:** none.
- The root panel can be dragged sideways: C5 no longer forces `draggable: false`, so a root whose template, workspace defaults or `configure(rootId, { draggable: true })` sets `draggable: true` reorders like any panel. The default stays `false`, so no existing root changes. Its neighbors slide aside live, and the drop re-anchors the panels it crossed to the root's other side in one commit, which flips their pinned state. `closable`, `parkable` and `placeable` on the root still answer `settings-conflict`. The root has no grab bar in the default frame; its own view draws a `Panel` with `grabProps` and spreads `usePanelDragProps()` onto `DragToClose`.
- The row's rest is saved: `WorkspaceState` gains an optional `scroll` (`{ panel, offset }`), written with the panels once a person has moved the row, and the next mount restores that stop in one instant glide, ahead of `tuning.initialScroll`. A file without it reads as before; a malformed one is dropped with an `invalid-saved-setting` note. **Migration:** none; an app that builds a `WorkspaceState` by hand may leave `scroll` out.
- `seedWorkspace` and `PanelSeed` in `phonux/testing`, for tests only: members of `WorkspaceOptions` that make a workspace restore panels under given ids with given `hostData`, slot count, permanent-column flag and live or parked state, through the path a saved file takes. A seed can sit left of the root (`side`), and `laterIds` names the engine ids of panels added afterwards. The `phonux` entry is unchanged.
- `usePanelSetDragging()` returns a setter for the dragging mark of the panel it is called in, so a host's own drag shows the chrome and `data-panel-dragging` without writing the attribute. It does nothing outside a row.
- `usePanelDots(...)` (`usePanelDots.ts`) is the headless state of a dot bar for a row: one dot per drawn panel, its width following the panel's width, the odd one hollow, the window oval, `selectDot(id)` to center a panel, and `startOvalDrag()` to drag the oval. The app draws and places it; the library writes the row only through its scroll writer, and Reduce Motion snaps a click. The panel setting `hollowDot` (template scope, default false) draws that panel's dot hollow.
- A workspace switch's motion is pinned by tests and a Chromium proof for each way of switching and each Reduce Motion source (`test/workspace-switch-scroll*.test.ts`). The column already slides on every path, so there is no behavior change.

- `tuning.chrome` takes six pixel settings for the chrome drawn around a panel: `headerGapPx` (the header pill's gap above the frame, also the grab bar's height), `grabPillWidthPx` and `grabPillHeightPx`, `headerInsetPx` (the header text's inset), and `footerPadXPx` and `footerPadYPx`. Their defaults are the values the library drew before, so nothing moves until a workspace sets one.

- `PhonuxLabels.pinFailed` and `unpinFailed`: the text a host announces when a pin or unpin request is refused. Defaults `Could not pin this panel` and `Could not unpin this panel`.
- A saved panel now carries an optional `uid` (`WorkspacePanelState.uid`, `u_` and 32 hex characters), made once when the
  panel is created and kept through save, restore, a copy of the file to another device and `undoClose`, so a later export,
  import or sync can match panels. It is not the panel's key or id, and nothing a host holds changes. File version stays 1.
  A file saved without uids restores unchanged and is written once with them. A library older than this one drops the
  field on its next save, so the uids are made again.
- `PanelViewProps<P>` names the props a template's `view` and `footer` receive (`panel`, `handle`, `manager`); `PanelTemplate` uses it.
  `phonux/testing` gains `createFakePanel(state?)`, a `ViewHandle` and `PanelReader` over one in-memory panel that record each operation
  in `calls` and answer an accepted result, so a view test needs no cast. `usePanelState(id)` now re-reads only when that panel changes.
- `theme?: (mode: 'light' | 'dark') => Theme` on `createWorkspace` and `createWorkspaceColumn`: the mount draws that theme with one `CssBaseline` instead of `createDefaultTheme`. `mode` is the window's color scheme. The column draws it once and its cells draw none of their own, which also ends a second `CssBaseline` in a column. A `wrap` must not draw its own `ThemeProvider` or `CssBaseline`.
- The contract for a value that is not there yet: `history`, `snapshots` and `labels` are optional on `Host`, the first frame of an auto-mounted workspace holds exactly what `createWorkspace` was given, and `workspace.update` carries the rest. `createFakeHost({ absent: ['history', 'snapshots'] })` renders the absent frame in a test.

- `configureTuning` is accepted before the workspace is attached or loaded (only a disposed workspace refuses), and `column.configureTuning(patch)` applies one tuning change to every workspace in the column, including ones added or restored later.
- `useWorkspace()` gives a view the manager of its workspace and `addPanel`, so a view such as History opens, closes, shows and creates other panels by key through the handles `panels.get(key)` returns. The type is `ViewWorkspace`: the panel manager plus `addPanel`, without `dispose`, `update` or `rename`, and the same object on every render. It is `undefined` outside a row that has a workspace. `useWorkspaceManager()` stays read-only.
- `AnyPanelTemplate`: `WorkspaceOptions.templates`, `root` and `registerTemplate` take a template of any params, so a template made with `definePanel` for typed params needs no cast. `addPanel` still checks `params`.
- `usePanelDragProps()` returns the `onClose` and `reorder` of the panel it is called in for `DragToClose`, both going through the panel's handle. The default frame uses it.
- A column of workspaces, one above the other. `createWorkspaceColumn(options)` renders itself like `createWorkspace`, and
  `column.addWorkspace(options)` is the one call that creates a workspace, adds it and returns its `WorkspaceHandle`. ArrowUp and
  ArrowDown move between workspaces (never while focus is in a field, widget, editor or dialog, or during a keyboard drag, and never
  with a modifier, a repeat or an IME composition); a button at the top and bottom center names the neighbor and moves there, and
  reads "Create new workspace" where there is none. Each workspace has a name input above its panels. A workspace now has an `id`
  that never changes, a `name` (default `Workspace <n>`) and `rename(name)`; `WorkspaceOptions` takes `id`, `name` and `onRename`.
  `ColumnStorage` keeps the list, the names and the current workspace, and the panels of each workspace under its id. New
  `PhonuxLabels` keys: `newWorkspace`, `goToWorkspace` and `workspaceName`. `WorkspaceColumn` draws a column for an app that mounts itself. `addWorkspace` takes `id`, `name` and `index` only: the column has one content, and `ColumnStorage.workspace(id)` is the one door to a workspace's panels.
- `tuning.phoneFit` (`'off'` by default, or `'fit'`) with `tuning.phoneFitMin` (0.82) and `tuning.phoneFitMax` (1.13): the default mount scales the
  phone (width and height together, whole pixels) so whole slots fill the window, within that band of the preferred size, and never cuts a panel at rest.
  `usePhoneSize()` returns the size a panel is drawn at; `useHost().device.size` stays the preferred size. Off, nothing changes.
  A hand-wired flow calls `usePhoneFit(containerRef, containerWidth, preferred, tuning, topInset?)` and gives the size to `useProvidePanels`
  and, with the new `Workspace` prop `phoneHeight`, to `Workspace`.
- `minWorkspaceWidth({ phoneWidth, fixedColumnCount, phoneSlots?, tabletWidth?, gap? })` (with the `MinWorkspaceWidthInput`
  type) gives the narrowest row container that shows every fixed column plus two phone slots, or plus one tablet panel
  (768) when that is wider, and `PanelsAPI.minWorkspaceWidth` reports it for the live row, from its phone width,
  `tuning.rowGap` and fixed columns, before the row is measured too. A host sets its window minimum from it (Tauri
  `setMinSize`). History alone at phone 390 and gap 16 is 1234; Profile and History at gap 24 is 1680.
- A template may declare the panel API level it was written against: `definePanel({ id, view, api: 1 })`. Leaving `api` out
  means the newest level, `PANEL_API` (also new, with the `PanelApiLevel` type). A level is the package major version the
  panel was written for. Before 1.0.0 level 1 moves with the prereleases; at 1.0.0 it is frozen. A level the library does not serve throws `invalid-template` from `definePanel`, `createWorkspace` and
  `registerTemplate`. Nothing changes for a template that sets nothing: there is one level today, and every level stays served until it is deprecated. In development the first render of a template logs one console.error when the props its level hands the view and footer lack a member the level promises or hold one of the wrong kind; `definePanel` and the header button items a view lists get the same treatment, and a setting or header button member newer than the template's level is reported the same way (nothing is newer with one level).

- `phonux/testing/row`: `renderWorkspace(workspace, { width })` renders a workspace with the real engine in a jsdom window on a virtual frame clock, and
  returns a driver with `scroller`, `panel(id)` (its `root`, `header`, `grabBar` and `footer`), `frames(count)`, `setWidth(width)`, `drag`, `release`, `press` and
  `dispose`. The entry also exports `frameClock` and `FRAME_MS`. Import it before `react`: it installs the jsdom window and the clock, so a test steps frames instead of
  waiting on real time. `jsdom` is an optional peer dependency, needed only for this entry. `createFakeHost` is unchanged and still only records.
- `memoryWorkspaceStorage` returns a `MemoryWorkspaceStorage`, with a readable `saved`: a copy of the state `save` stored last, null before the first save.
- A grab-handle drag can be dropped somewhere the app draws, such as a preview strip of the workspace above or below. `DragToClose` follows the pointer up as well as down (a drag up springs home on release; the drag-down close rule is unchanged), takes `closeOnRelease` (default true; false makes a release anywhere spring back and close nothing) and calls `onDragMove({ x, y, clientX, clientY })` on every move and `onDragEnd({ offsetX, offsetY, clientX, clientY })` on release, typed as `GrabDragMove` and `GrabDragEnd`. The dragged panel's slot is drawn above the row's other slots from the moment the drag engages until it has settled, on either axis. **Migration:** none; a box that is dragged upward now moves with the pointer where it stayed still.

### Fixed

- After a reload, a panel made by `addPanel` or New view could take the key of a restored panel (`web~4`), because the counter behind default ids restarts at launch. `addPanel` then returned the restored panel and two rows could share one saved entry and one lock. A restore now moves the counter past every restored key. A workspace with its own `newId` is unchanged.
- An arrow key a control already used no longer also steps the row. A resize grabber that narrowed a panel with ArrowLeft or ArrowRight
  stepped the row the same way, so the leftmost panel left the window on each press (and, under Hide or Off, the resized panel could be faded).
  The row now skips a keydown whose default was prevented, so a control that handles an arrow key calls `preventDefault()` on it; an arrow nothing handles steps as before.

## 0.2.0-rc.3

### Breaking

- `createWorkspace` renders itself. With a `document` it now creates a full-window element on `document.body` (or renders into the
  `mount` element you give it), measures it and mounts `HostProvider`, `Workspace` and `PanelRow` for you, so `definePanel`,
  `createWorkspace` and `addPanel` are a whole app. **Migration:** an app that renders the workspace itself passes
  `mount: false` to `createWorkspace`; without it the workspace mounts a second root and the first `useProvidePanels` to
  attach wins. A `PanelRow` given a workspace that also mounts itself warns once in development, naming `mount: false`.
  Without a `document` (node, SSR) nothing is mounted. The components and `useProvidePanels` stay public for a custom flow.
- A workspace holds its own templates: the module-level template map is gone, so two workspaces on one page can define different
  templates under one id and no workspace sees another's. `resolveView(key)` resolves plain views only; a template renders
  through the row of the workspace that holds it.
- The USB phone-detect prompt is gone, with nothing in its place. Removed from `phonux`: `PhoneDetectPrompt`,
  `PhoneDetectPromptProps` and `DetectedPhone` (also from `phonux/testing`'s re-exports). Removed from
  `PhoneDeviceAPI`: `detectedPhone`, `dismissDetectedPhone` and `resizeForDetectedPhone`, and from `createFakeHost`
  their stubs. Removed from `PhonuxLabels`: `phoneConnected`, `phoneConnectedText`, `phoneModel`, `resize` and
  `dismiss`, which only the prompt read. The phone size, `PHONE_MODELS`, `findPhoneModel` and `chooseModel` stay. A
  host that rendered the prompt deletes it and its `detectedPhone` wiring.

### Added

- The README quickstart is the default start (`definePanel`, `createWorkspace`, `addPanel`) with the hand-built `HostProvider`,
  `Workspace` and `PanelRow` row shown after it. Both blocks are read out of the README by marker, type-checked, and run in
  `test/readme-quickstart.test.ts`; `npm run smoke` builds and runs the packed README's quickstart against the tarball.
- `createWorkspace` takes what an app hands `HostProvider`, `Workspace` and `useProvidePanels` as options: `device`, `settings`,
  `history`, `snapshots`, `labels`, `topInset` and `panels` (`useProvidePanels` inputs such as `onPanelsClosed`, `defaultView` and
  `capture`), plus `wrap`, a component rendered around the row inside the host. `workspace.update(live)` gives the auto-mounted
  host new values; it takes only those members, notifies readers only when data changed, and refuses `root`, `templates`,
  `storage`, `mount` and `wrap` with `invalid-options`. Types: `WorkspaceLive`, `WorkspacePanelsInput`, `WorkspaceWrapProps`.
- Default frame: a template's view that draws no `Panel` or `PanelFrame` is drawn inside the library's frame (header with the
  panel's title, grab bar for the drag-down close and reorder, phone frame, template footer). A view that draws any part of a
  frame itself is unchanged. New per-panel setting `frame` (`'auto'` default, `'none'` opts out). The first panel of a bare
  template mounts its view twice, once bare and once framed. `PanelFooter` now counts as a part of a frame a view draws.
- `HostProvider` takes a `HostInput`: a `Host` whose `settings` and `device` may be left out (a hidden settings column and
  `DEFAULT_PHONE_SIZE`). `useHost()` still returns the resolved `Host`, the same default objects every render.
- `createWorkspace`'s `mount` option: an element to render into, or `false`.
- `usePanelResizing()` has a third item, `setDrawnWidth(px | null, pin?)`: while a panel is marked resizing, a host draws it `px`
  wide with no glide so a grabber follows the pointer, and the panels after it, its height and its size box follow on the same frame.
  It is held between one slot and what fits, never writes `slots` and never reaches the stop list, capacity or the live set. `pin: 'end'`
  keeps the right edge still for a grabber on the left. End the drag with `setSlots(nearest)`, `setDrawnWidth(null)`, `setResizing(false)`. The
  row's centering margin now snaps under Reduce Motion instead of gliding.
- Whole panels only: new workspace tuning `shrinkOutOfView` (`'off'` default, `'visible'`, `'hidden'`) for a row that steps
  (`rowGesture: 'step'`). With `'visible'` the row moves one slot at a time: every panel steps through every size on its way in (1,
  2, ... its own width) and on its way out (its own width, ... 2, 1), drawn smaller where the window would cut it, never cropped, so
  `[2, 2, 2, 2]` takes twice the steps and a panel's page lays out at each size. `slots` is never written; `PanelSummary.drawnSlots`
  and `size` report what is drawn. With `'hidden'` the room stays as margin and no panel is drawn part way, not even mid-glide; `'off'`
  is today's behavior. New `usePanelResizing()` returns `[resizing, setResizing]` for a resize grabber or any drag: while a panel is
  marked it reads as dragging, no other panel's drawn width changes, and the row does not scroll.
- A header button has two forms, told apart by the `icon` key: with `icon` the label is only the accessible name (as before),
  without it the label is drawn as the button's text (`HeaderButtonIconForm`, `HeaderButtonTextForm`). `icon: undefined` is
  rejected as invalid settings. `usePanelHeaderButtons` items carry `form: 'icon' | 'text'` (`PanelHeaderButtonItem` is now
  a union), with `icon` undefined in the text form. Text longer than 9em is clipped with an ellipsis and, with no `tooltip`
  declared, shows in full as the tooltip.
- Slot sizing: a panel is n whole slots wide, a slot being one phone width with the row gap between slots; its height
  stays the phone height. New per-panel settings `slots` (the choice; `formFactor` becomes its view: 1 phone, 2 tablet,
  3 or more desktop) and `maxSlots`. `PanelSizeBox` snaps its resize under Reduce Motion and for a panel with `animated: false`. `PanelsAPI.setSlots(id, slots)` and a `setSlots` verb on the
  handle resize by a count, clamped to `maxSlots` and to what fits the window; `PanelSummary` gains `slots`, `maxSlots`,
  `drawnSlots` and `fitSlots` (the most slots that fit the window), and `size.height` is the drawn height. A person's resize is saved as `overrides.slots`, and the
  panel's own count on the panel when it is not its tier's own; History's count is saved as `rootSlots`.
- A fixed column (`parkable: false`, History) keeps the size settings its own template, host or instance asked for
  (`resizable`, `formFactors`, `formFactor`, `slots`, `maxSlots` stand together), so History can be resizable. Unasked, a
  fixed column is still one phone slot, and a workspace default never unlocks one. A new `resizable-capped` note says a
  `resizable: true` cannot grow because `maxSlots` resolves to 1.
- `ACTIVE_ATTRIBUTE`, `DRAGGING_ATTRIBUTE` and `CHROME_ATTRIBUTE` (the `data-panel-*` names `Panel` writes), and `CHROME_PARTS` with
  the `ChromePart` type (the values of `CHROME_ATTRIBUTE`: `header`, `grab-bar`, `footer`), are exported from the package
  entry so a host stops repeating the strings. The DOM is unchanged.
- `PanelsAPI.maxFitPanels`: how many phone-width panels, permanent columns such as History included, the window fits at the
  current phone width and row gap, so a host can offer a cap relative to the window without repeating the row's arithmetic.
  `null` until the row is measured; it never reads below the permanent columns plus one, as the row's own floor, and pinned
  panels are not subtracted. Optional on the interface, so a 0.1.0 host still type-checks.
- Panel chrome API, all through the panel API with defaults that reproduce today's look (chrome always drawn):
  - `useActivePanel()` returns `[activeId | null, setActive]`, `usePanelActive()` and `usePanelDragging()` read one panel's
    marks. A press or focus anywhere inside a panel (a portaled dialog it opened and a focused iframe included) makes it the
    one active panel, until another is used or the panel closes or parks; the host may set it. The state is per Workspace,
    never saved, and only the panels that gain or lose a mark render. `Panel` writes `data-panel-active` and
    `data-panel-dragging` on its root so a host can style from them. A panel is dragging from the moment a drag engages on
    either axis until it settles; a horizontal drop that hops ends it at the release.
  - `tuning.chrome` `{ mode, fadeMs, slideMs, slidePx, graceMs }`, a workspace-only leaf, defaults `'always'`, 120, 140, 8, 250.
    With `mode: 'hover-or-active'`, `Panel` fades its header, grab bar and footer out unless the panel is hovered, holds
    focus, is active or is dragged, and always shows them on a device that cannot hover. The fade is opacity only, so a hidden
    part keeps its space, stays hit-testable and stays in the tab order; it runs on Motion, so a theme's global
    `transition: none` does not stop it, and takes no time with `fadeMs` 0, `animated: false` or Reduce Motion (the system
    setting or the app's `MotionConfig`). `slideMs`, `slidePx` and `graceMs` are carried for the host's own icon row and
    read through `usePanelTuning().chrome`; the library draws only the fade.
  - `PanelHeaderButtons` is one roving-focus toolbar (see Changed).
  - `Workspace` derives `rowResizeSettled` itself when the host gives none: the row glides again 1.25 slide durations
    (500 ms at the default slide) after the width last changed, at once under Reduce Motion. A supplied `rowResizeSettled`
    wins, as before.
  - `PhonuxLabels` gains `pin`, `unpin`, `lock` and `unlock` (English defaults Pin, Unpin, Lock, Unlock).

- `tuning.maxLivePanels`: an integer of 1 or more that caps how many unpinned panels the row keeps live (`null`, the default,
  is no cap and changes nothing). The leftmost panels beyond it park, as a narrow window parks them, and in a scrolling row
  such as History's the window's width no longer decides: exactly N unpinned panels are live at any width. A pinned panel is
  neither counted nor parked by the cap. Opening, showing, undoing a close, pinning, unpinning, moving and dropping a panel
  across History keep to it, and `configureTuning({ maxLivePanels })` applies at once. No row that reaches the document holds
  more than N: the panels of a restore, a replayed `addPanel` or a seeded list arrive with the excess already parked, and a
  panel the cap parks is never mounted. With `revealOnScroll` `'never'` on the panels, scrolling the row brings nothing back;
  a hidden panel returns by `show`, a History click or an undo. A raise of `maxLivePanels` through `configureTuning` brings back
  only the most recently capacity-parked panels, in one commit, up to the new value; a panel the host hid is not among them. This is a workspace setting the host chooses; the stored
  per-person max-panels choice retired in 0.2.0-rc.1 (below) stays retired.

- Tuning leaves for values that were literals, each at the value the code always used: `tuning.gestureQuietMs` (150, the
  silence that ends a row-scroll wheel gesture, beside `gestureLockMs`), `dragToClose.restMs` (50) and
  `dragToClose.velocityWindowMs` (100), which decide the speed a drag release reads, `slide.closeExitEase` (`'easeIn'`, or
  `'easeOut'`, `'easeInOut'`, `'linear'` or a cubic bezier) for the curve every close leaves along, and `slide.glideEase`
  (`'cubic-out'`, today's curve, 1 - (1 - t)^3; also `'linear'` or a cubic bezier) for the row's own scroll glides, which do
  not follow `slide.ease`. `ROW_LAYER_Z` exports the slots' stacking (base 1, raised 2, dragged 3), below every
  `OVERLAY_Z` layer. Nothing changes at the defaults.

- Two more values that were literals are tuning leaves, each at the value the code always used: `tuning.resizeSettleSlides`
  (1.25, a workspace-only number from 0 to 10 that multiplies `slide.durationSec` into the wait before the row's centering
  margin glides again after a resize; 0 settles at once) and `tuning.chrome.fadeEase` (`'easeOut'`, the curve Motion applies
  to a fade given only a duration; also `'easeIn'`, `'easeInOut'`, `'linear'` or a cubic bezier). `fadeEase` is a required member
  of the resolved `ChromeTuning`, so a host that builds a whole `ChromeTuning` object (a test double, a fake) now has to give
  it; a patch to `tuning.chrome` or a host that only reads the resolved value is unaffected. The `FadeEase` type is exported.

### Changed

- The default frame animates its size. A bare view's header, grab bar, phone frame and footer are drawn in one box that takes the new
  size at once and eases to it over the slide, so a panel that steps through its sizes no longer jumps to each one while its
  neighbors glide. `PanelSizeBox` is the same scale now instead of Motion's `layout="size"`: it starts in the commit, on the clock of
  the slot's slide, so a neighbor stays one gap from it even when the commit takes longer than a frame. Self-framed views are unchanged.
- License: phonux is now PolyForm Noncommercial 1.0.0 (SPDX `PolyForm-Noncommercial-1.0.0`), free for personal and other
  noncommercial use, with commercial use through a separate paid license. 0.1.0 and 0.2.0-rc.2 stay MIT. The package now
  ships `THIRD_PARTY_NOTICES.md` for the MIT-licensed phone-model entries.
- **Default behavior change.** A resized panel is now whole slots wide: a tablet is two slots (796 at a 390 phone and a 16 px
  gap, was 768) and a desktop panel is every slot the window fits (two at a 1000 px container, was a 968 px clip), so a
  panel's edges land on the row's stops. An unmeasured row draws a desktop panel three slots wide (was 1200 px). A hand-built
  entry with no `slots` keeps the old tier widths.
- `PanelsAPI.setFormFactor`, the `formFactor` setting and `formFactors` are deprecated in favor of `setSlots`, `slots` and
  `maxSlots`. They keep working through 0.2.0-rc.3 and are removed in rc.4. A person's resize is now saved as
  `overrides.slots`; a file holding only `overrides.formFactor` still reads as that tier's count.
- **Default behavior change.** The header buttons are now one Tab stop with roving focus, as a toolbar should be: Tab enters
  the row once, Arrow Left and Right, Home and End move along it, a disabled button is skipped and never holds the stop, and
  the row carries `role="toolbar"`, `aria-orientation="horizontal"` and, for a string title, `aria-label`. Before, every button
  was its own Tab stop. Tests that tabbed button by button, and the four header goldens, changed with it.

- A stepping row (`rowGesture` `'step'`, the default) now shows only whole panels: as many as fit the window, the leftover
  width split evenly on both sides, and every step, `scrollTo`, drag release, pin, close and window resize lands on a stop
  where the shown panels are whole, instead of stopping part-way through the first or last panel. The other panels fade
  out, and fade in and out between stops as the row travels, so no neighbor peeks at an edge. `RowNumbers` gains `stops`,
  `stopSpans` and `endPad`, and `computeRowNumbers` takes `wholePanels`; `free` and `off` rows are unchanged.
  `scrollTo` with `align` `'start'` or `'center'` lands on the nearest stop that shows the panel.

- A panel dragged sideways by its grab bar now reorders the row live: the panels the drop would cross slide aside, each by the
  dragged panel's own width plus the row gap, as the pointer passes the same half-way points the release uses, and slide back
  if the pointer returns. The dragged panel is drawn above them until its spring home ends. The order, anchors and saved
  workspace still change only at the drop, by the same hop count, so a host's `usePanelReorderSteps` + `move` loop needs no change.
- With Reduce Motion on (the system setting, or the app's `MotionConfig`), the panels that make room during that drag snap to their
  slots instead of sliding, and the dragged panel's own move to its new slot at the drop snaps too; enter, exit and park slides are
  unchanged.
- `npm run release:check` fails, before it asks the registry, when `package.json` and `package-lock.json` (the top-level
  `version` and `packages[""].version`) disagree on the version, or when the lockfile is missing. The message names both.

### Fixed

- Widening a panel from its left grabber keeps its right edge where it was. A width drawn with `setDrawnWidth(px, 'end')` holds the
  right edge during the drag, but the release settled onto the stop nearest the scroll the row had, so the edge jumped by a stop
  spacing (609 px at 390 px phones and a 16 px gap) under `shrinkOutOfView` 'off' and 'hidden', and under 'visible' the row stayed on a
  stop that drew the widened panel shrunk to one slot. The Workspace now reads the panel's rect from the element when
  `setResizing(true)` is called and, at the release, lands on the stop nearest the scroll that puts that edge back (the left edge for a
  width pinned at `'start'`). The edge rests within half the gap between neighboring stops of where it began, and exactly where a stop
  is at that scroll. No new option, and a host that ends the mark without a drawn width settles as before.
- While a panel is dragged by its grab bar, the page no longer selects or highlights text or photos across the other panels, and
  a photo no longer starts a native image drag. `user-select`, `-webkit-user-select` and `-webkit-user-drag` are `none` on the
  document element from the press until the release, a `pointercancel` or the unmount, and come back exactly as the host had
  them, so overlapping drags are safe. A selection made before the drag is cleared once the drag begins, and a plain click on
  the grab bar leaves it. There is no setting to turn it off.
- `revealOnScroll` `'never'` now holds in a row whose strip fits its window: a wheel step, Shift+wheel or arrow key there
  used to swap a hidden panel in through the 0.1.0 `scrollRow` path whatever the setting said, and swaps in none now.
- A panel dragged sideways and released over a new slot now appears in that slot at once, with Reduce Motion on or off: before, its slot
  slid to the new place while the box sprang home, so it read as snapping back from the side it came from. A release that hops
  nowhere still springs the box home.
- A plain press (no movement) on a grab bar while the box springs back after a drag no longer leaves the box a fraction of a pixel
  off its slot: the press stops the spring so it is not fought, and when it ends without becoming a drag the box now springs
  the rest of the way home.
- Dragging a panel to the end of the strip no longer widens the row: the dragged box is drawn no further than the row's end, so the
  scroll container's scrollable width (and the scrollbar of a `free` row) holds still during the drag. The release still reports
  the pointer's real offset, so the hop count is unchanged.
- A stepping row now reaches its last stop in Firefox. The row's end space is one element, `endPad` plus the row gap wide, in place
  of the scroll container's right padding and a zero-height box. Firefox left the empty box out of the scrollable width, so the range
  ended one end pad short, the glide to the last stops was clamped, and the row stepped back instead of ending on the stop that
  draws the leaving panel at one slot. The row's layout in WebKit and Chromium is unchanged.
- The size glide keeps the library's chrome true. While a panel eases to a new width the frame's corners, the header pill's ends and the
  grab bar's pill stay circular arcs of the theme radius and the 1 px edge stays 1 px drawn, where the one scale squashed them for
  about 0.4 s of every step. The frame's and the header pill's edge is now an inset shadow with no border, so the content keeps its
  size; the header pill's horizontal padding is 13 px (12 and the 1 px the border held) and its vertical padding 1 px, and a
  caller's own `px` or `py` on a `PanelHeader` no longer includes the edge. A view's own content and the header buttons are still
  scaled by the box.

## 0.2.0-rc.2

### Added

- `PanelTemplate.footer`: a component, given the same props as `view`, that every panel made from the template shows at the
  bottom of its `PanelFrame`, inside the frame and below the scrolling content. `PanelFooter` draws it; `PanelFrame`
  does by default and `footer={false}` leaves it out for a view that renders `PanelFooter` itself.
- `PhonuxLabels`: English defaults for the library's visible strings, replaced through `PanelsInput.labels` (the title of
  a panel `create()` opens), `Host.labels` (the unregistered-view placeholder and the `PanelHeaderRow` empty title) and
  `PhoneDetectPromptProps.labels` (its text and accessible names).

### Changed

- The row's wheel gesture is snappy and continuous: `tuning.gestureLockMs` is now 60 ms (was 350) and starts at a step
  instead of being re-armed by every wheel event, and after it a wheel that is not slowing steps again. A wheel or
  swipe that keeps moving steps panel after panel; a trackpad flick whose deltas fade is still one step.
- `DragToClose` takes its pointer gesture from `@dnd-kit/core` (a new regular dependency) instead of Motion's drag. Its props,
  `DragHandleProps`, `ReorderHandle`, `DRAG_CLOSE`, the close rule, the hop offset, pinning and edge scrolling are as before;
  Motion still draws the box and runs the release spring.
- A host that is not a browser can use the library without stubbing browser concepts. `url` is optional on
  `PanelSummary`, `PanelState`, `ClosedPageEntry` and `WorkspacePanelState`, and a saved file whose panels lack one is
  still loaded. `create()` no longer defaults it to a blank page: the url is the empty string, and the closed-log entry
  carries the panel's own title (the empty string when it has none), so the host decides what an untitled entry shows.
- `Host.history` and the `PhoneDeviceAPI` members `defaultSize`, `models`, `chooseModel`, `detectedPhone`,
  `dismissDetectedPhone` and `resizeForDetectedPhone` are optional. A host holding only `device.size` and `panels`
  (beside `settings`) renders `Panel` and `PanelRow`.
- A `create()` without a `view` opens `PanelsInput.defaultView`; with none it opens a panel with no view, which renders
  the unregistered-view placeholder. The zero-argument overload and the event guard are unchanged.

### Fixed

- Adding a panel whose template declares `headerButtons` after the row is mounted no longer makes React log "The result of
  getSnapshot should be cached": `getState()` returns the same object until the panel's state changes, also before its first commit.
- Pinning a panel under React 19.2 StrictMode left the panel it moved past (History) stuck at its old place, under the
  pinned one, until a reload: a slot that a reorder moves now restarts its slide to its new rest.
- A panel dragged past a neighbor under React 19.2's StrictMode no longer stays at its drag offset, overlapping the
  panel beside it and leaving a gap: the box keeps its release spring running when React runs its effect cleanup and
  setup again.

## 0.2.0-rc.1

### Breaking

- Gone from `phonux`: the 22 deprecated aliases, ten values and three types, `SettingsAPI`'s four max-panels members and
  `PanelsInput.storedMaxPanels`; the Removed list below names each one and what replaces it.
- A panel built through a workspace now scrolls where 0.1.0 parked it at capacity, and its container's `overflow-x`,
  centering margin and `maxLiveWidth` change with it. A hand-built entry keeps parking.
- `ProvidedPanels` gains required members (`rowScroll`, `rowNumbers`, `tuning`, `scrollTo`, `followPanel`), so a typed
  fake of it stops compiling.
- `clearAll` keeps locked entries, `usePanelCloseEligible` is `collapsible && !locked`, `undoClose` consumes its batch
  once and reports only the ids it restored, and a raw call on an id that holds a manager token does nothing.

### Added

- `configure(patch)` on a panel handle, `configure(id, patch)`, `configureTemplate(templateId, patch)` and
  `configureTuning(patch)` on the manager change settings after a panel exists, each in one commit and each refusing
  whole with a typed `ConfigureResult` (`wrong-scope`, `settings-conflict`, `tier-not-allowed`, `instance-limit`,
  `busy`) or throwing `invalid-settings` for an unknown key or a bad value. A view's own handle takes only `title`,
  `listed`, `layer`, `formFactor`, an anchor `placeOnAdd` and `enterFrom: 'anchor'`. The workspace's per-panel tuning
  leaves now reach the panels that resolve their own settings.
- `configureTemplate(id, { multiple: false })` answers `instance-limit` with the count while a declared panel of the
  template is closed, a panel of it is inside the undo window, or an instance not named like the template is in the row;
  `maxInstances` is lowered against the row's entries only.
- `configureTemplate` naming `maxInstances` on a template that resolves to `multiple: false` still stores the limit and
  answers one `max-instances-moot` note in `ConfigureResult.notes` and through `onNote`.
- `headerButtons`: a panel declares generic title-bar buttons as slots keyed by id with `icon`, `label`, `onClick`,
  `side`, `order`, `pressed`, `description`, `tooltip`, `disabled`, `hidden` and `sx`. `Panel` draws them as MUI
  IconButtons (`Panel`'s new `headerButtons` prop, `false` to leave them out; `PanelHeaderRow`'s new `leading` prop holds
  the start side), `usePanelHeaderButtons()` lists them and `PanelHeaderButtons` draws them for a view with its own
  header. A press is the person's gesture. A panel that declares none renders what it did.
- `pin()` and `unpin()` on a panel handle apply the panel's pinning definition in one commit, `pinningWhenNotLive` and a
  deferred pin decide what a parked, hidden or closed panel does, a person's pin is saved as `overrides.parkable`, and
  `resetLayout(id | 'all')` on the manager clears overrides and deferred pins and re-places by default. The result types
  `PinResult` and `ResetResult` are exported; `PanelWindow` gains the session-only `deferredPin`.
- A `configure` of `parkable` on a parked, hidden, closed or undo-window panel follows `pinningWhenNotLive` as `pin()` does:
  it is refused (`would-reshape-row`, or `is-closed` for a closed panel), shows the panel and flips it in one commit
  (`shown: true`), or waits as a deferred pin listed in `later`. A flip that changes nothing the panel reads is never
  refused or deferred, and a `configure` that names `parkable` cancels a waiting flip.
- `PanelWindow` gains the optional `instance`, `overrides`, `applied` and `declared`, and `PanelsInput` gains
  `templates` and `declared`: a workspace file now remembers what a person moved or resized (`overrides`), the
  `placeOnAdd` that placed each panel (`applied`) and the layer a panel was made with (`instance`), so a changed default
  moves only the panels nobody touched. The new keys are additive and a 0.1.0 file restores unchanged.
- A Host-bag `create({ view })` naming a template obeys its `hostCreatable`, `multiple` and `maxInstances`; a restore is exempt.
- TSDoc on every export of `phonux` and `phonux/testing` and on every member of the exported interfaces, so editors show
  what a prop or call means. `npm run check:api-report` now also fails on an `(undocumented)` line in `etc/`.
- `PanelWindow` and `PanelRowEntry` gain the optional `marker`: an entry with `marker: true` holds the anchor point
  of a row without a History panel and is never drawn, priced, counted as a fixed column or hopped over.
- `usePanelCapabilities()`: what the panel a view sits in lets a person do (`closable`, `draggable`, `placeable`,
  `resizable` and the allowed `formFactors`); outside a row it returns the library defaults.
- `PanelWindow` and `PanelRowEntry` gain the optional `settings` (the resolved settings an entry was made under)
  and `key`. A hand-built entry has neither and behaves as before.
- `PanelsInput` gains `tuning` (a partial `WorkspaceTuning`; the engine reads `saveQuietMs`, `gestureLockMs`,
  `returnTieBreak` and `dropTieBreak`, each defaulting to today's value) and `onNote`, which receives the notes the
  engine raises while it works and swallows whatever it throws.
- `usePanelTuning()`: the look tuning of the panel a view sits in (`rowGap`, `dragToClose`, `slide`, `hopFraction`,
  `edgeScroll`); outside a row it returns the library defaults.
- `usePanelReorderSteps()`: `steps(offsetX)` is `reorderStepsForOffset` over the slot's neighbors, the row gap and the
  panel's hop fraction; outside a row it is 0.
- `slideToTransition(slide)`: the Motion transition for a `SlideTuning`, `PANEL_TRANSITION` itself for the default.
- `Workspace` and `PanelRow` gain the optional `tuning` prop, and `ProvidedPanels` gains `tuning`, the resolved
  workspace tuning to hand to a `Workspace`.
- `reorderStepsForOffset` takes an optional fourth argument, `hopFraction` (default 0.5).
- `DragToClose`'s `onClose` is optional: without it a release past the close line snaps back.
- `usePanelHidden()`: true while the panel a view sits in is parked with its view kept mounted and the slot is hidden, so
  the view can pause its own work; false while live, while sliding out and outside a row.
- `computeRowNumbers` and the type `RowNumbers`: one pure result for a row's widths, resting offsets, margin, strip and
  window, which the shell, the row and the capacity all read.
- `PanelsInput.workspaceDefaults`: the workspace's panel settings. Given, a panel made by `create()` and a panel
  restored from `storage` carries the settings they resolve to; without it entries are built as before.
- `ProvidedPanels` gains `rowScroll` and `rowNumbers`, `Workspace` gains the optional `rowScroll` and `rowNumbers`
  props, `PanelRow` gains the optional `rowNumbers` prop, and `RowLayoutInput` gains the optional `reservedWidths`.
- `ProvidedPanels.scrollTo` and `followPanel`. `scrollTo(id, align?)` asks the row to scroll to a panel after the next
  commit, and a new panel, an activated panel, an undone close and a panel that was in view when it was moved, placed
  or resized are scrolled to through the same request, per their `scrollOnOpen` and `scrollOnMove`.
- `createWorkspace(options?)`: a workspace made outside React from templates, an optional root, storage and settings, fed to a row through the new `PanelsInput.workspace`. `addPanel` declares a panel, before or after the row is ready, and returns a read-only `PanelHandle` (`id`, `templateId`, `getState`, `getSettings`, `subscribe`) valid before mount and after unmount. `workspace.panels` is a `PanelManager` (`get`, `list`, `getSnapshot`, `subscribe`) whose snapshot is reference-equal until something changes. `PanelRow` gains the optional `workspace` prop that lets a template's view receive its `handle` and `manager`.
- `usePanelStates(filter?)`, `usePanelState(id)` and `useWorkspaceManager()`: the snapshot, one panel's state and the reader, for a view inside a row that has a workspace.
- A declared panel whose `afterClose` is `stay-closed` is remembered when the person closes it and not created at the next launch; an undo forgets it.
- `memoryWorkspaceStorage(initial?)` from `phonux/testing`: a `WorkspaceStorage` that keeps the file in memory.
- Panel handles gain `show`, `hide`, `toggleVisibility`, `close`, `open`, `move`, `place`, `setFormFactor` and
  `scrollTo`, each returning a `PanelResult`: `{ ok: true, changed }`, or `{ ok: false, code, message }` with a
  `PanelRefusal` code, and a refusal touches nothing. The view of a panel receives the same verbs for itself, with no manager.
  `toggleWhenClosed`, `showWhenClosed` and `hideWhenLast` are enforced through them, `open()` re-adds a closed declared
  panel at its `placeOnAdd`, and a closed anonymous instance answers `is-closed`.
- `PanelResult` is exported as a type.
- `undoClose` restores a closed panel through its current settings: `undoPlacement` decides where it lands, and a
  workspace-less host keeps the 0.1.0 behavior.
- `configure({ snapshot: 'never' })` asks the host's `CaptureTrigger` to `evict` that panel's stored picture once, from the
  commit's layout effect, for a live, parked, hidden or protected panel. A closed record or a panel inside its undo window
  stores the edit and asks nothing at the call.
- A `configure` call that leaves a held panel unlisted (`{ listed: false }`, or a `null` that restores an unlisted
  derived value, also while a flip of `parkable` waits) raises the `hold-unlisted` note, in `ConfigureResult.notes` and
  through `onNote`, once per call, whatever the panel's `revealOnScroll`; a call that shows the panel or is refused
  whole raises none.
- New runtime values on `phonux`, 19 in all: `PANEL_SETTINGS_CATALOG`, `LIBRARY_PANEL_DEFAULTS`,
  `LIBRARY_TUNING_DEFAULTS`, `resolvePanelSettings`, `mergePatch`, `definePanel`, `PanelManagerError`,
  `usePanelCapabilities`, `usePanelTuning`, `usePanelReorderSteps`, `slideToTransition`, `usePanelHidden`,
  `computeRowNumbers`, `createWorkspace`, `usePanelStates`, `usePanelState`, `useWorkspaceManager`,
  `usePanelHeaderButtons` and `PanelHeaderButtons`; `memoryWorkspaceStorage` is on `phonux/testing`.
- Saved workspace files keep `version: 1` and gain additive keys, written only for entries that carry `settings`: per
  panel `key`, `instance`, `overrides` (`anchor`, `formFactor`, `parkable`), `applied` and `closable`, and at the top
  `dismissed` (at most 256) and `root`. Settings themselves are never saved.

### Changed

- Within one turn (one handler, timer, promise continuation or effect) a second operation on a panel the first one acts on
  now answers `busy` through the handle, a close is exclusive among handle calls, and the raw `close`, `undoClose`,
  `activate`, `move`, `reanchor` and `setFormFactor` of `ProvidedPanels` hold the same gate: a raw call on a panel a handle
  call holds does nothing. Two raw calls on one panel, and `create` and `clearAll`, behave as before. Two closes through
  the handles can no longer undo in the wrong order; the raw pair still can (the pin is `LIMIT:3`).
- The view handle a template receives has fourteen members (`id`, `templateId`, `getState`, `getSettings`, `subscribe` and
  the nine verbs), where it had five.
- A throw inside the restore, once left the workspace unsettled with saving stopped for the session, now takes the
  failed-load path: the workspace settles and the next change saves.
- A parked entry whose `keepMounted` is true keeps its view mounted and hidden (`display: none`, `inert`,
  `aria-hidden`) instead of unmounting it after the park exit, and `Panel` unregisters from the capture registry while
  hidden.
- An entry that carries `settings` is parked, returned and held by its `startVisibility`, `hideStickiness`,
  `hideWhenLast`, `capacityReturn`, `returnPriority`, `evictionRank` and `evictionOrder`, and releases its
  `useViewState` values at a park when its `viewState` is `reset-on-park`. The park levers act only on a panel whose
  `overflow` is `park`. A hand-built entry has none of these and parks, returns and keeps its view state as before.
- `applyTemplate(entry, resolved, 'create')` also writes `live`: `startVisibility` `parked` creates the entry parked,
  and `live` never revives an entry handed in parked.
- A panel that is added parked (restored from a saved workspace, or put back by `undoClose`) is held per its
  `hideStickiness`: it stays parked until shown, as before, and an `until-room` one also returns when room opens.
- The row gesture's lock and the workspace save delay are read from `PanelsInput.tuning`; `WORKSPACE_SAVE_QUIET_MS`
  stays exported from the persistence module as an alias of the one default, 500.
- `clearAll` keeps an entry whose `clearable` setting is false. An entry seeded with `locked: true` and
  `collapsible: true` used to be removed by it; it is kept now, like History and a permanent column.
- `usePanelCloseEligible` is also false for a locked entry, and `usePanelReorderEligible` follows the
  `draggable` setting (true for every collapsible entry unless it is set false).
- A `close` the engine refuses (an unknown or locked id) no longer asks the host's `CaptureTrigger` for a picture.
- `onPanelsRestored` lists only the closes that were reported and restored; it is not called when there are none.
  Before, it listed every id of the batch, including one `undoClose` skipped because the id was already back.
- The undo window ends at the latest of each close's `undoWindowMs` after that close, and no close shortens it;
  with the default 10 000 ms that is the 0.1.0 behavior, where every close restarted the window.

- An entry that carries `settings` is placed by `placeOnShow` when it is shown, by `placeOnReturn` when it returns on
  its own, and by `undoPlacement` when `undoClose` restores it, with `placeFallback` and an `onNote` note when the
  value cannot be honored; it enters from `enterFrom`, leaves by `exitTo` and `closeExit`, stacks by `layer` and
  skips its slide when `animated` is false. A hand-built entry places, enters and leaves as before.
- `undoClose` reads its batch from a ref that the first call empties, so a second call in the same handler restores
  and reports nothing (it used to report the same log ids twice), and it skips a closed panel whose key is already
  in the row, not only one whose id is.
- `PanelsInput.tuning` also reads `rowGap`, `dragToClose`, `slide` and `hopFraction`, each defaulting to today's value
  (16, the drag-to-close numbers, the 0.4 s slide with a 0.18 s close exit, 0.5); a member out of range takes its
  default. The gap, the slot travel, the close and snap-back numbers, the slide and the hop rule read the one
  resolved value instead of fixed constants.
- `DragToClose` reads the slot's `closable` at the release and when its exit ends: a box locked in between springs
  back and does not call `onClose`.
- An entry that carries settings scrolls instead of parking unless its `overflow` is `park`: the row lays out every
  such entry, and a strip wider than the window scrolls, hiding its scrollbar under the default `rowGesture`.
- Park exits start from the panel's rest in a scrolling row, one span to either side, instead of the row's origin.
- A hand-built row is unchanged: its entries have no settings, park at capacity and keep their numbers.
- With `rowGesture` `step`, a swipe or arrow on a scrolling row scrolls one panel instead of swapping; a parked panel
  still comes back by the gesture, per its `revealOnScroll`. `free` and `off` install no wheel or key listener.
- The strip is scrolled once per mount to `tuning.initialScroll` after the restore has settled, unless a wheel or
  pointer-down reached the row first.
- Dragging a panel's grab bar to the window edge scrolls a scrolling row (mouse and pen); `scrollOnDrag` `none` and
  `tuning.edgeScroll` turn it off or tune it. A drag already in flight keeps the mode and the numbers it began with;
  a configure of either reaches the next drag.
- `WorkspaceStorage.save` may return a promise as well as nothing. The saved baseline now advances only after a save
  succeeds, so a save that throws or rejects is reported once (`onError`, else `console.error`) and the next change
  saves again; the baseline used to move before the call, and a failed save was not retried until the state changed to
  something else. A save that settles after a newer one started leaves the baseline alone, and no timer retries.
- `WorkspaceStorage.save` is now typed `void | Promise<void>`, so a function whose body is an expression returning
  another value, such as `(s) => log.push(s)`, no longer compiles; give it a block body.
- The step gesture on a scrolling row scrolls by panel where 0.1.0 swapped a parked panel in.
- In a scrolling row `ReorderHandle.onDragEnd`'s offset includes the scroll distance the drag covered, so a hop count
  computed from it matches what the person saw.
- A row built through a workspace sets its container's `overflow-x` to auto when it scrolls, takes its centering margin
  from the row numbers and reads `maxLiveWidth` from `computeRowNumbers`; a hand-built row keeps `overflow-x: hidden`.
- A panel built through a workspace defaults to `overflow: 'scroll'`; set `overflow: 'park'` to keep 0.1.0's parking.
  The `PanelsAPI` doc comments now say parking applies to panels whose `overflow` is `park`.
- Going back to 0.1.0 costs the saved extras: 0.1.0 reads a `version: 1` file and writes only the keys it documents, so
  the person's overrides, the applied placement and the dismissed list are lost at its next save.

### Removed

- The 22 deprecated aliases left by the renames before 0.1.0. Use the current names: `DeviceAPI` ->
  `PhoneDeviceAPI`, `PhoneAPIs` -> `Host`, `PhoneAPIsProvider` -> `HostProvider` (its prop is `host`),
  `PhoneAPIsMissingProviderError` -> `HostMissingProviderError`, `usePhoneAPIs` -> `useHost`,
  `PanelComponent` -> `ViewComponent`, `registerPanelView` -> `registerView`, `resolvePanelView` ->
  `resolveView`, `PhoneView` -> `Panel`, `PhoneViewProps` -> `PanelProps`, `PhoneFrame` -> `PanelFrame`,
  `PhoneFrameProps` -> `PanelFrameProps`, `PhoneFrameHeader` -> `PanelHeader`, `PhoneFrameHeaderProps` ->
  `PanelHeaderProps`, `PhoneFrameHeaderRow` -> `PanelHeaderRow`, `PhoneFrameHeaderRowProps` ->
  `PanelHeaderRowProps`, `PHONE_CORNER_RADIUS_UNITS` -> `PANEL_CORNER_RADIUS_UNITS`, `phoneCornerRadiusPx` ->
  `panelCornerRadiusPx`, `phoneFrameScrollSx` -> `panelFrameScrollSx`, `phoneFrameBareSx` -> `panelFrameBareSx`;
  from `phonux/testing`, `createFakePhoneAPIs` -> `createFakeHost` and `FakePhoneAPIs` -> `FakeHost`.
- The `./internal/panelModel` and `./internal/directionalTransition` keys of the source `package.json`, with
  their two API reports and configs. The published package never exported them; it exports `.` and
  `./testing`, as before.
- Ten values and three types no longer importable from `phonux` (none was reachable from `phonux/testing`); the
  package's own files still use them. Each group and what to use instead:
  - `OverlayProvider`, `OverlayStore` and its types `Item` and `Entry`: `HostProvider` already mounts the overlay
    provider, so `OverlaySlot` and `WindowOverlay` work without it.
  - `PanelRowSlot`: `Workspace` and `PanelRow` mount the slots; `GAP`, `PANEL_TRANSITION` and `PanelSizeBox` stay.
  - `shouldCloseOnRelease` and its type `ReleaseMeasure`: `DragToClose` applies the release rule.
  - `computeRowOrder`, `deriveAnchorsFromOrder`, `summarisePanel` and `computeMaxLiveWidth`: `useProvidePanels`
    orders the row and builds `PanelSummary` values; `computeRowLayout` stays.
  - `CaptureRegistryContext`: mount `CaptureRegistryProvider` instead.
  - `vendorLabelForUsbVendorId`: it only worded the phone-detect prompt, which is gone too (see Breaking under Unreleased); `PHONE_MODELS` and `findPhoneModel` stay.
- `SettingsAPI.maxPanelsOnScreen`, `fitCount`, `minPanelsOnScreen` and `setMaxPanelsOnScreen`, and
  `PanelsInput.storedMaxPanels` (also gone from `createFakeHost`). Breaking, and a design choice listed for
  review in Jojos-Creations/phonux#2. `SettingsAPI` keeps `settingsColumn`. The app passes nothing in place of
  `storedMaxPanels`; a view that needs the window width measures its own container.

## 0.1.0

First release. The package was extracted, history kept, from phonux-app at commit `76817a2`.
