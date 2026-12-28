# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

ZMK firmware configuration for **Kibård**, a custom split keyboard. The firmware runs on `nice_nano_v2` controllers (nRF52840 BLE) on both halves.

## Building firmware

Firmware is built via GitHub Actions — push to the repo and download the `.uf2` artifacts from the Actions run. The build matrix is defined in `build.yaml` and produces `kibard_left`, `kibard_right`, `kibard_v2_left` and `kibard_v2_right` (plus `settings_reset`).

The board target is `nice_nano//zmk`, not `nice_nano_v2` — Zephyr 4.1's hardware model v2 replaced the old name with `nice_nano@2.0.0//zmk`, and ZMK board definitions now require the `zmk` variant. Since `config/west.yml` tracks ZMK `main`, `.github/workflows/build.yml` calls `build-user-config.yml@main` to match.

`tools/build-firmware.sh` builds the same targets locally, in the Docker image CI
uses (`zmkfirmware/zmk-build-arm:stable`), and writes `firmware/<artifact-name>.uf2`
(git-ignored). Pass artifact names to build only some, e.g.
`tools/build-firmware.sh kibard_v2_left`. The west workspace is kept in
`~/.cache/kibard-zmk` (override with `KIBARD_ZMK_WS`). It is fetched once, and
`west update` runs again only when `config/west.yml` changes or `--update` is
passed. Without `--update`, a local build uses the ZMK `main` from the last fetch,
while CI always builds the newest.

## Architecture

### Hardware layout

Split keyboard, 5 columns × 4 rows per half, `col2row` diode direction. The matrix transform is 10 columns × 4 rows with 4 thumb keys:

```
Left half (col 0–4)    Right half (col 5–9)
[ 0  1  2  3  4]       [ 5  6  7  8  9]   row 0
[10 11 12 13 14]       [15 16 17 18 19]   row 1
[20 21 22 23 24]       [25 26 27 28 29]   row 2
         [30 31]       [32 33]            thumbs (row 3)
```

Left half = BLE central + USB host. Right half = BLE peripheral only.

### Key files

| File | Purpose |
|------|---------|
| `boards/shields/kibard/kibard.dtsi` | Shared matrix transform and kscan skeleton |
| `boards/shields/kibard/kibard_left.overlay` | Left half GPIO pin assignments |
| `boards/shields/kibard/kibard_right.overlay` | Right half GPIO pin assignments (col-offset = 5) |
| `config/kibard.keymap` | All layers, behaviors, macros, combos |
| `config/kibard_left.conf` | Left: split central + BLE |
| `config/kibard_right.conf` | Right: split peripheral + BLE + USB |
| `boards/shields/kibard_v2/` | v2 shield: same matrix via `kibard.dtsi`, its own pins, nice!view on the left half only (the right half's rows 0 and 1 use the nice!view SPI pins P0.17 and P0.20, so it must not get the display shields) |
| `config/kibard_v2.keymap` | Includes `kibard.keymap`, so both versions share one keymap |
| `config/kibard_v2_left.conf`, `config/kibard_v2_right.conf` | v2 copies of the conf files, plus `CONFIG_ZMK_DISPLAY` and the Strata screen on the left. Settings changes must go in both versions |
| `config/west.yml` | ZMK revision pin (`main` — see Layer lock) |
| `src/appcompanion/` | Vendored layer-status firmware source — see its README |
| `src/strata/` | Vendored nice!view status screen (v2 left half), ported to LVGL 9 and showing the layer name — see its README |
| `tools/strata-*.py`, `tools/strata-preview.sh` | Regenerate the screen's font and icon C data; render a host preview of every layer's screen |
| `CMakeLists.txt`, `Kconfig`, `zephyr/module.yml` | Make this repo a Zephyr module: shield board root plus the vendored sources |
| `build.yaml` | GitHub Actions build matrix |
| `companion/` | Layer-display host files (`config.ini` + rendered layer images) — see `companion/README.md` |
| `tools/render-layer-images.sh` | Regenerates `companion/images/` from the keymap via keymap-drawer |
| `tools/sync-oryx.py` | Diffs the upstream ZSA Voyager layout in Oryx against this keymap — see below |
| `tools/oryx-snapshot.json` | Last-synced Oryx revision; the baseline `sync-oryx.py` diffs against |
| `companion/install.sh` | Symlinks `companion/` into a Keyboard Layers App Companion checkout |

### Keymap layers

Defined in `config/kibard.keymap`. Layer indices:

| # | Name | Activation |
|---|------|-----------|
| 0 | Graphmod (default) | base layer |
| 1 | Symbols | M / Ä hold on Graphmod (`lt L_SYM`, pos 22, 27), or left inner thumb hold (`LT_SK L_SYM LSHIFT`, pos 31) |
| 2 | Symbols+ | `HML_LT L_SYMP SE_AT` / `HMR_LT L_SYMP SE_PLUS` hold on Symbols (home-row pinkies, pos 10, 19) |
| 3 | Numpad | left thumb hold (`LT_SPC L_NUM SPACE`, pos 30), or `to L_NUM` from Navigate |
| 4 | Mouse | `HML_LT L_MOUSE N` hold (pos 10) |
| 5 | Alpha+ | right thumb hold (`LT_TH L_ALPHAP TAB`, pos 33), or `lt L_ALPHAP N0` on Numpad (pos 33) |
| 6 | Navigate | right thumb hold (`LT_TH L_NAV RET`, pos 32) |
| 7 | Vim | `lt L_VIM B` / `AS_V` (`lt L_VIM V`) hold on Graphmod (pos 14, 15), or `AS_P` / `AS_K` hold on Graphmod (`lt L_VIM`, pos 21, 28) |
| 8 | Functions | `to L_FUNC` from Navigate (pos 2) |
| 9 | BT (Bluetooth/system) | `AS_W` (`lt L_BT W`) / `lt L_BT U` hold on Graphmod (pos 1, 8) |
| 10 | Hex | `LT_TH L_HEX SE_PLUS` / `LT_TH L_HEX SE_POUND` hold on Numpad (pos 19, 14) |
| 11 | Mouse fast | left thumb hold (pos 31) on Mouse |
| 12 | Mouse slow | left thumb hold (pos 30) on Mouse |
| 13 | Workspace | `HML_LT L_WKSP Y` hold on Graphmod (pos 20); Ctrl+Alt+H and Ctrl+Alt+A at pos 12, 13 |

`L_MAIN` always equals `L_GRAPHMOD` (layer 0); `&to L_MAIN` on the Numpad, Mouse, Navigate, Functions and BT layers is the way back. The only combo defined is `combo_esc`: positions `1+2` within 40 ms sends `ESC`, on the Graphmod layer only (on Alpha+ those keys are T and K), and only after 150 ms with no other key press (`require-prior-idle-ms`), so W+D mid-word stay letters.

### Layer lock

Each of the Numpad, Mouse, Navigate, Vim and BT layers has a lock key at
position 3 (`G` on the base layer): `&tog L_NUM`, `&tog L_MOUSE`, `&tog L_NAV`,
`&tog L_VIM`, `&tog L_BT`. On Numpad, Mouse and Navigate, Backspace and Delete sit below it
at positions 21 and 22. Hold the layer's activation key,
tap its lock key, release the hold — the layer stays on; tap the lock key again
to drop back to Graphmod.

This relies on ZMK's layer *locking* ([zmk#2717](https://github.com/zmkfirmware/zmk/pull/2717)):
`&to` and `&tog` mark a layer locked, and a locked layer ignores deactivation
from non-locking behaviors such as the `&mo` inside `LT_TH`/`LT_SPC`/`LT_SK`/`&lt`. It is not in
v0.3, which is why `config/west.yml` tracks ZMK `main`. Custom layer behaviors
opt in with a `locking;` property; `&mo` deliberately does not lock.

### Thumb layer-taps

`LT_TH`, `LT_SPC` and `LT_SK` are the layer-tap hold-taps (`&mo` hold,
`tapping-term-ms = 200`, `quick-tap-ms = 150`). They differ on purpose:

- `LT_SPC` (Space/Numpad, pos 30) is `balanced` with `require-prior-idle-ms = 100`.
  Space is pressed mid-typing constantly, so within 100 ms of another key it
  taps instantly, and a roll where Space is released last stays a space.
- `LT_TH` (every other layer-tap: Return/Navigate, Tab/Alpha+, plus
  `+`/Hex) is `hold-preferred` with no `require-prior-idle-ms`.
  Alpha+ and Navigate are held mid-word, so an idle guard would turn a fast
  hold into Tab or Return.
- `LT_SK` (Shift/Symbols, pos 31) taps `&sk`, not `&kp`: a tap is a sticky
  Shift for the next key, and a hold is Symbols, `hold-preferred` like `LT_TH`.
  `&sk` has `quick-release`, so the Shift ends when the next key goes down,
  not when it comes up, and a fast roll doesn't capitalize two letters.
  No key holds Shift on the thumb anymore. Sticky Shift survives home-row mod
  presses, so tap it and then Ctrl+T gives Ctrl+Shift+T. Navigate, Numpad,
  Functions, BT and Workspace have `&trans` at pos 31, so the same key works
  there. For Shift+arrow selection, Navigate has `&kp LSHIFT` at pos 11.

### Mouse speed

Layers 11 (`L_MFAST`) and 12 (`L_MSLOW`) hold nothing but `&trans` — they exist
so the pointing input listeners can scale events while one is held from the
Mouse layer. The scaling lives in the `&mmv_input_listener` / `&msc_input_listener`
overrides near the top of `kibard.keymap`; the two numbers are
`<multiplier divisor>` (16 max each), and they are the only place to tune speed.

### Home row mods

`HML` (left hand) and `HMR` (right hand) are `zmk,behavior-hold-tap` with `flavor = "balanced"`, `tapping-term-ms = 250`, `quick-tap-ms = 175`, `require-prior-idle-ms = 150`, `hold-trigger-on-release`, and positional `hold-trigger-key-positions`: the opposite hand plus all four thumbs, so a mod held with a thumb key (Space, Shift, Return, Tab or a thumb layer) fires without waiting out the tapping term. Rolling a home-row key into Space nested (Space released first) can therefore fire the mod; `require-prior-idle-ms` keeps that from happening mid-typing. Home row mod order, index→pinky (inner to outer): Alt / Ctrl / Shift.

`HML_LT` is `HML` with `&mo` as the hold, used for N (pos 10) → Mouse and for
`@` on Symbols (pos 10) → Symbols+; since the thumbs are hold triggers, the mouse speed
layers work right after it. `HMR_LT` is its right-hand mirror, used for `+`
on Symbols (pos 19) → Symbols+.

Alpha+ has the same home row mods as Graphmod: Super on N (pos 10, inside `AK_NV`), Shift on J (pos 11, inside `AK_J`), Ctrl on R
(pos 12, inside `AK_R`), Alt on G (pos 13, inside `AK_G`), Alt on P (pos 16, inside `AK_P`), Ctrl on X and
Shift on Å (inside `AK_AA`). `tools/sync-oryx.py` expands one-argument `#define`s before reading
bindings.

### Adaptive keys

`AS_*` behaviors in `kibard.keymap` are one-way adaptive keys on Graphmod
(urob's `zmk-adaptive-key` module): right after the trigger, a key types a
different letter. Two are swaps `[X, Y, Z]`, where right after X keys Y and Z
trade places (a pair of adaptive keys pointing at each other): `[U, E, O]`
and `[S, D, C]`. The rest are one-way: `HD → HÅ`, `HK → HJ`, `KC → KE`, `KP → KO`, `PK → PO`, `PC → PR`, `FC → FL`, `HC → HL`, `FQ → FJ`, `OQ → OA`, `GW → GS`, `KW → KU`, `CW → CH`, `UW → UK`, `NR → NN`, `MV → MT`, `Esc K → Esc .`, `Esc Ö → Esc -`, `Shift+I E → I␣` (only after a capital I), and C repeats L or M (`LC → LL`, `MC → MM`).
They live on `AS_E`, `AS_R`, `AS_O`, `AS_D`, `AS_C`, `AS_Q`, `AS_P`, `AS_K`, `AS_W`, `AS_V` and `AS_OO` (which keep their holds: Vim on P, K and V, BT on W, Ctrl+Alt on Ö). A rule fires only while typing: the
trigger must be pressed less than `AS_IDLE_MS` (400 ms) earlier, with no modifier
other than Shift (`strict-modifiers` plus `LS`/`RS` triggers via `AS_TRIGGER`),
so shortcuts like Ctrl+F don't trigger it. Adapted output is a plain `&kp` with
no home-row-mod or layer hold.

`AK_*` are one-way adaptive keys on Alpha+ (layer 5): `J- → JÄ`, `F- → FÄ`, `JZ → JO`, `JE → JU`, `KE → KU`, `KZ → KO`, `PX → PP`, `ÅX → ÅE`,
`ÅP → ÅK`, `ÅJ → ÅR`, `FD → FÖ`, `AD → AL`, `ED → EL`, `ÖB → ÖR`, `VP → VÄ`, `TK → TV`, `ST → SV`, `KT → KV`, `LN → LV`, `DB → DJ`, `FB → FJ`, `TG → TJ`, `DF → DY`, `NG → NY`, `BG → BY`, `SG → SY`, `ZG → ZY`, `XG → XY`, `FG → FY`, `GR → GY`, `JR → JA`, `JX → JA`, `KX → KA`, `VX → VA`, `JÅ → JE`, `MR → MÖ`, `RG → RR`, `MG → MA`, `EZ → EE`, `EI → EU`. J, Å, X and Z live only on Alpha+, so these
finish common bigrams without releasing the layer. The left half of Alpha+ is
`T K S Caps` on top (pos 0 is `&none`), `N J R G L` on the home row and
`V F D B PrtSc` below. `FD` and `ÖB` chain: base F, then D and B on Alpha+
(pos 22, 23), types `för`. Ö is also a plain key on Alpha+ (pos 29), so J Ö B types `jör`; `:` is at pos 25.
L (pos 14) has no rules, so base F, then D, L and J on Alpha+ types `följ`. `AD → AL` and `ED → EL` put L next to F
(pos 21) for `alf` and `elf`; to get a D after A or E, use the base-layer D.
`DB → DJ`, `FB → FJ` and `TG → TJ` type J after D, F and T. V sits under the pinky (pos 20), and `TK → TV`, `ST → SV`, `KT → KV` and `LN → LV` also
type it after T, S, K and L. A and Y are not on Alpha+: `JR → JA`, `JX → JA`, `KX → KA`, `VX → VA` and `MG → MA` type A after J, K, V and M, and
`DF → DY`, `NG → NY`, `BG → BY`, `SG → SY`, `ZG → ZY`, `XG → XY`, `FG → FY` and `GR → GY` type Y. Like the `AS_*` keys, they fire only
within `AS_IDLE_MS` of the trigger, but without `strict-modifiers`.

`AK_LPAR`, `AK_RPAR`, `AK_EQUAL`, `AK_LBRACE` and `AK_RBRACE` do the same on Symbols, for
contractions: right after `'`, `(` types T, `)` types S, `=` types V, `{`
types D and `}` types M (`don't`, `it's`, `I've`, `I'd`, `I'm`). Because `')` is common in
code (`f('x')`), a fast `'` then `)` types `'S`. Backspace, then `)`, gets the paren.

`AK_N` on Symbols+ (pos 17) types `/` right after `~` (pos 16), for `~/`. The
`&tilde` macro ends with the Space that completes the dead key, so its trigger
is `SPACE`: Space then Symbols+ N within `AS_IDLE_MS` also types `/`.

`AK_MINUS` on Alpha+ (pos 27) sends Enter right after `;`, to end a line
without leaving the layer. Its trigger is `SE_SEMI` (Shift+comma), so a plain comma
doesn't trigger it. Right after J or F it types Ä (`J- → JÄ`, `F- → FÄ`).

A new `AS_*` or `AK_*` key needs an `EQUIVALENT` entry in `tools/sync-oryx.py`
and a label in `tools/keymap-drawer.yaml`.

### Swedish key defines

All `SE_*` macros at the top of `kibard.keymap` map Swedish characters and symbols to their positions on a Swedish keyboard layout (e.g. `SE_AA`, `SE_ADIA`, `SE_OO` for å, ä, ö). On the base layer ä and ö sit directly on keys (`SE_ADIA` at pos 27, `SE_OO` at pos 29 via `AS_OO`); pos 9 is `&none`. Å lives on Alpha+ (`AK_AA` at pos 18, with Shift on hold), and on the base layer D types it right after H (`HD → HÅ`).

`&caps_word` has its `continue-list` overridden with `SE_UNDER`/`SE_MINUS`, since
the default `UNDERSCORE` is US `_` (Swedish `?`). Caps word shifts only A–Z
keycodes, so å, ä and ö (`LEFT_BRACKET`, `APOS`, `SEMI`) end it and stay lowercase.

Symbols+ has ≤ and ≥ at pos 21 and 22 (`&lte`, `&gte`), and ≈ at pos 15 under
Symbols' `=` (`&approx`). The Swedish layout has no key for them, so the macros use Linux Unicode entry (Ctrl+Shift+U, code point,
Space), which works only in apps with IBus/GTK input.

### Vim macros

The Vim layer provides keyboard macros for `:w`, `:w!`, `:q`, `:q!`, `:qa`, `:Gwrite`, and `Ctrl+W` window navigation (h/j/k/l).

### Staying in sync with the Voyager (Oryx)

The Kibård keymap is a hand-port of a ZSA Voyager layout kept in Oryx
(`ORYX_LAYOUT_ID`, default `6ye0X`). `tools/sync-oryx.py` fetches that layout
from Oryx's public GraphQL API, folds the Voyager's 52 keys onto the Kibård's
34 positions, and reports what moved:

| Command | Purpose |
|---------|---------|
| `tools/sync-oryx.py` | Keys changed in Oryx since the last sync, with suggested ZMK bindings. Exits 1 if any. |
| `tools/sync-oryx.py snapshot` | Record the current Oryx layout as ported — run after editing the keymap, commit alongside. |
| `tools/sync-oryx.py show [N]` | Draw an Oryx layer in Kibård geometry. |
| `tools/sync-oryx.py compare` | Full Oryx-vs-`kibard.keymap` audit (`--hide-blank` drops `&none`/`&trans` noise). |

`tools/oryx-snapshot.json` is the last-synced state; it is the diff's baseline
and belongs in the commit that ports the change.

Both boards hold Symbols on the middle fingers, M and Ä (pos 22, 27), and Vim
on P and K (pos 21, 28). The Kibård keeps `<`, `>`, `}` and `_` on Symbols at
pos 21, 22, 27 and 28, and `vim_win_right` on Vim at pos 28, where Oryx has
`&trans`. Oryx can't bind a key on the layer that its own hold activates;
on the Kibård, holding one middle finger leaves the other free.

Two tables in the script encode the port and are asserted on every run, so a
rename or reorder in Oryx fails loudly instead of diffing the wrong layers:

- `POSITION_MAP` — Voyager key index → Kibård position (the Kibård uses the
  Voyager's inner 5 columns of rows 1–3, plus both thumb pairs).
- `LAYER_MAP` — Oryx layer → ZMK layer. The two differ in order: Oryx
  6 Vim → ZMK 7, Oryx 7 Navigate → ZMK 6, Oryx 9 Hex → ZMK 10, Oryx 10
  workspc → ZMK 13. ZMK layer 9 (Bluetooth) and the mouse speed layers 11
  and 12 have no Oryx counterpart, so nothing maps onto them.
