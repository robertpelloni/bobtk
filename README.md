# bobtk

**bobui / bobtk — the super toolkit library.** (Renamed from `btk` on Dec 18, 2026, per Robert's approval.)

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No code merging has been done;
merging starts only after this staging is reported.

btk is the unification of the bcs / bqt / bgtk line into one super toolkit
library, with simultaneous cross-ports for each major language
(C, C++, Rust, Go, C#, Java, TypeScript, Python). **bobui** is the display
name of its UI layer. The build instructions live in
[BUILDER-PROMPT.md](BUILDER-PROMPT.md).

## Merge — blib absorbed (Dec 18, 2026)

Robert ruled Dec 18, 2026: **btk + blib merge — approved.** blib's 19 `libs/`
reference submodules (qtbase, qtdeclarative, gtk, kwidgetsaddons, kxmlgui,
JUCE, ultimatepp, wxWidgets, imgui, flutter, Avalonia, JavaFX, WinUI, slint,
lvgl, electron, tauri, raylib, and the upstream matt-attack/GWEN) now live
here under `libs/`, at the same pins blib carried. blib's `family/` set
(bcs / bqt / bgtk) duplicated this repo's `refs/` entries at identical pins
and was not duplicated. Note the two GWENs are distinct: `refs/gwen` is
Robert's robertpelloni/GWEN; `libs/gwen` is the upstream matt-attack/GWEN.
Combined reference set: **35 submodules** (16 `refs/` + 19 `libs/`). The blib
repository is retained as archived reference history.

## Reference submodules (`refs/`)

| Path | Source | Pin |
|---|---|---|
| refs/bcs | robertpelloni/bcs | fd8d7d008474b451de85abdde87e069c3427d8cf |
| refs/bqt | robertpelloni/bqt | d0ddf3517913daca8836841614fa70e1b4cdddd4 |
| refs/bgtk | robertpelloni/bgtk | fbb446c9bbe8e200b703b6437d5bc20a064d1392 |
| refs/bobfilez | robertpelloni/bobfilez | 55ae87d158918d4f4ee24c1d9f5f92bfd2f7e5e6 |
| refs/omniaudio | robertpelloni/omniaudio | 809314d74ff4454e8c2d7045a3c99951b3396c8e |
| refs/omnimesh | robertpelloni/omnimesh | b3ddc792569f591442525e61a219af59f845bf05 |
| refs/omniinput | robertpelloni/omniinput | e1e61ec1dcb7e2cef9289eefbbad22f117465a0a |
| refs/native-fy | robertpelloni/native-fy | f1b1b72ff704c75101615ec11d1027c59fcb579e |
| refs/glint | shadijhade/glint | fea4e9d3386ed3a2d57d8be183967238abda8fa1 |
| refs/Arke | Koimsurai/Arke | 668e68e00d06edbff20f2ff7a1b750d2bdcd505e |

Pins verified live on 2026-12-18. glint and Arke are pinned at the exact
commits bobfilez references them at. The registry for this program is the
explorerexedecompiled lane's split registry
(`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §5).

## Program order

1. btk staging (this repo) + **blib** companion repo — the other major UI
   libraries given the same improve/mix/rename treatment.
2. Merge of the lines as bobui/bui/btk.
3. **bobwm** — window manager rebuilt with bobui/btk (gtk, kde, and
   explorer.exe references).
4. **Explorer redo** — explorer.exe reversed via the private 19045 corpus and
   redone clean-room with bobui.

## Added Dec 18, 2026 — TUI/GWEN portable families (Robert's ruling)

| Path | Source | Pin |
|---|---|---|
| refs/gwen | robertpelloni/GWEN | d4e2ebcc68a4eb456d20993562f47322acd906a4 |
| refs/ratatui | ratatui/ratatui | 87dd4e3b853bd2edc622112243c00deae1f47590 |
| refs/ftxui | ArthurSonzogni/FTXUI | 51cb501b1b755e8d29e82507d6758542dae7142c |
| refs/textual | Textualize/textual | f69e7d783f28bea326823a6a8d03ac7c2f4e6a18 |
| refs/tcell | gdamore/tcell | fd2decc29b3c2e093b1024cdf95c999e91b94fa0 |
| refs/notcurses | dankamongmen/notcurses | 96416359253d88b6cf0d51fa255bf706594cb136 |
