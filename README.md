# Morsey — CW Morse Trainer

Version 2.0

A single-file, zero-dependency web app for learning to copy Morse code (CW) by ear. Open it in any modern browser — no build step, no install, no network required. Progress is saved locally.

**Live demo:** https://abperiasamy.github.io/morsey/ (enable GitHub Pages to activate)

## Features

- **Learn mode** — tap any key to instantly hear its CW code and see the dits & dahs, so you can explore the alphabet at your own pace.
- **Progressive drills** — letters (Koch order), numbers, symbols, and a mixed set. A new character unlocks after 10 in a row in that drill, not from another mode. **Next key** counts toward it, and keys not in play yet are dimmed. Answer as soon as you recognize the code; you don't have to wait for it to finish.
- **Ham-radio practice** — callsigns built from letters you have unlocked, Q-codes and CW abbreviations, prosigns sent as one character, and full QSO phrases (`CQ CQ DE W3AB`, `UR RST IS 599`, …).
- **Realistic audio** — 600 Hz sine tone generated with the Web Audio API, with proper dit/dah/character timing.
- **Adjustable speed** — 5–35 WPM character speed, plus optional Farnsworth (QRS) spacing. Default is 20 WPM characters at a 12 WPM overall pace. QRS Off is standard on-air spacing at the selected WPM.
- **On-screen + physical keyboard** — type your answer, use `Hint` to reveal the pattern, or `Replay` to hear it again.
- **Paddle on every mode** — a USB paddle or straight key (VBand `[` `]` or Lakey mouse buttons) answers Learn, the copy drills, and Send. Settings chooses Straight, Iambic A, or Iambic B. Send is where you practice sending.
- **Stats & persistence** — streak, accuracy, and correct count are kept per mode. Progress is stored in the browser for this address and lasts until you press Reset, including after the tab is closed. Other open tabs pick up the changes, but each keeps its own mode. Cookies are not used.
- **CW reference chart** — full letters/numbers/symbols lookup, one tap away.
- **Mobile-first** — responsive layout tuned for phones through desktop.

## Usage

Just open `morsey.html` in a browser. That's it.

```sh
# or serve it locally
python3 -m http.server
# then visit http://localhost:8000/morsey.html
```

### Modes

| Button | Mode |
| --- | --- |
| **Learn** | Tap keys to hear codes; no scoring |
| **ABC** | Letters, Koch teaching order |
| **123** | Numbers |
| **Sym** | Punctuation. `=`, `+`, and `(` are marked as the prosigns BT, AR, and KN |
| **Mix** | Letters + numbers combined |
| **Callsign** | Callsigns from unlocked letters, plus a digit |
| **QCode** | Q-codes and CW abbreviations |
| **Prosign** | Procedural signals, each sent as one fused character |
| **QSO** | Full on-air phrases |
| **Send** | Practice sending. The same paddle also answers the other modes |

### Keyboard shortcuts

| Key | Action |
| --- | --- |
| Letter / number / symbol | Answer the current prompt |
| `Space` | Replay the code (or word/sentence separator in QSO mode) |
| `` ` `` or `~` | Toggle hint |
| `Tab` | Cycle to the next mode |
| `Esc` | Close Settings or the reference chart |

`[` is dit and `]` is dah in every mode. In **Send**, letter keys are idle. `Space` plays the letter, and `` ` `` or `~` or **Hint** shows its pattern.

## Physical key

Every mode takes the common USB-C practice adapter (3.5 mm jack, “Lakey” and “VBand” modes). Plug the key into the adapter before the USB plug, so it can tell a straight key from a paddle. Leave the cursor on the page, off the buttons. The right-click menu stays off.

| Adapter | How to select it | What Morsey hears |
| --- | --- | --- |
| VBand / keyboard | Hold both paddles while inserting USB | `[` held = dit, `]` held = dah |
| Lakey / mouse | Insert USB normally | Left button = dit, right button = dah |

A finished character is the answer on Learn and on the copy drills. On a word or a QSO phrase, keep sending; a word gap inserts the space. **Settings** chooses the key for every mode. **Send** is where you practice it:

- **Straight** follows the key itself. A short press is a dit and a long press is a dah, judged against the WPM row. Either paddle wire, either bracket, or either mouse button closes the key.
- **Iambic A** and **Iambic B** run a paddle keyer at the selected WPM, using the same split as Yaesu ELEKEY-A and ELEKEY-B. Iambic A finishes the element underway when both paddles are released. Iambic B (the usual setting, and the paddle keyer in an Icom) sends that element plus one opposite element when the other paddle closed during the element or the gap after it. **Swap** exchanges dit and dah if the paddle is wired the other way.
- **Drill** asks for a letter from the Koch set you have unlocked in ABC. New letters still unlock from the ABC drill.
- **Free** decodes whatever you send, including numbers and punctuation.

QRS spacing is for copying. Sending speed follows the WPM row, which stays on the page.

## Tech

Plain HTML, CSS, and vanilla JavaScript in one file. Audio via the Web Audio API; state via `localStorage`. The key adapter is a normal keyboard or mouse, so the page uses those events directly. No frameworks, no dependencies, no backend.

## License

GPL-3.0-or-later. Copyright (C) 2026 Anand Babu Periasamy ([@abperiasamy](https://x.com/abperiasamy)). See the license header in `morsey.html` and https://www.gnu.org/licenses/gpl-3.0.html.
