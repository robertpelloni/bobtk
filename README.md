# bobtk

**bobtk — the super toolkit library** (display name of its UI layer: **bobui**). Renamed from `btk` on Dec 18, 2026, on Robert's approval.

## Status — Dec 29, 2026

Layer 1 of BDK. bobtk is the unification of the bcs / bqt / bgtk toolkit line into one super-toolkit, and on Dec 18, 2026 it absorbed **blib** (Robert's ruling): blib's 19 `libs/` references now live here at the pins blib carried, and the blib repository is retained as archived history. Two distinct GWENs are kept apart on purpose: `refs/gwen` is Robert's robertpelloni/GWEN; `libs/gwen` is the upstream matt-attack/GWEN.

Scope: the toolkit every BDK layer above builds on — widgets, UI primitives, and the TUI/GWEN families — designed as generic, standalone, reusable UI infrastructure. No code merging has been done; the references below are the staged ingredients.

**Build state: PARKED by Robert's standing ruling.** The BDK build is parked — the structure below is intact and held for the build when Robert authorizes it. Parked is not abandoned, and nothing in this repository is under active development.

**Program:** BDK (Bob Development Kit), United Beats Technology Company (United Beats LLC). Layer record: the BDK split registry, held by the BDK hub lane.

## Pinned references (35)

| Path | Source | Pin |
|---|---|---|
| libs/avalonia | https://github.com/AvaloniaUI/Avalonia.git | 42413f0d2651663679d924f5c0a9601c214bd08f |
| libs/electron | https://github.com/electron/electron.git | a433d84d42cfcd59ecef72e49db6e0937341b742 |
| libs/flutter | https://github.com/flutter/flutter.git | fc7c2e12af384d27476d287f759a86977e1ba067 |
| libs/gtk | https://github.com/GNOME/gtk.git | d16ea3818d40a6ef21b85dad5b6b95abf65a9a71 |
| libs/gwen | https://github.com/matt-attack/GWEN.git | cda4170e30d7d3640270373a7632ae97a15a66b3 |
| libs/imgui | https://github.com/ocornut/imgui | 8dde375683cea5269785c31aa8f9e506f4ecce1d |
| libs/javafx | https://github.com/openjdk/jfx.git | 31f6bcf2f39562b7cdfc7fafa6162765e7709691 |
| libs/juce | https://github.com/juce-framework/JUCE.git | 70ab2dbca5af5768dea1c1c2de71cff9f74e7c85 |
| libs/kwidgetsaddons | https://github.com/KDE/kwidgetsaddons.git | 7660c5398fdbeda4c579b8f26c59c1fe7fd6c389 |
| libs/kxmlgui | https://github.com/KDE/kxmlgui.git | f2e8b983fe05936ec2e5223adce265ea1425ac23 |
| libs/lvgl | https://github.com/lvgl/lvgl.git | a927455a7075e529f1d398224edad0598b365e07 |
| libs/qtbase | https://github.com/qt/qtbase.git | f19525218d41f1424aacb4d4f9c59bc1db607c75 |
| libs/qtdeclarative | https://github.com/qt/qtdeclarative.git | 3e4da74f55ce5f087b0777a0b6bd9d93d2b06149 |
| libs/raylib | https://github.com/raysan5/raylib.git | 2b48faf0e3e8aeea97e0e4c5df8b47b586baf49f |
| libs/slint | https://github.com/slint-ui/slint.git | 9d7cec40478e0105a50926ab32c0ce07a4faed9a |
| libs/tauri | https://github.com/tauri-apps/tauri.git | acbafd457c499f61f1dab258b9c25838f2389164 |
| libs/ultimatepp | https://github.com/ultimatepp/ultimatepp.git | 2d9955dc8da12176449f632b374eaab828a188c4 |
| libs/winui | https://github.com/microsoft/microsoft-ui-xaml.git | a4cb74542853a3976e6c54aef54a4a88d6f9a486 |
| libs/wxwidgets | https://github.com/wxWidgets/wxWidgets.git | 083d5055dde8f8c098bfe93e07b961534952bf4b |
| refs/Arke | https://github.com/Koimsurai/Arke.git | 668e68e00d06edbff20f2ff7a1b750d2bdcd505e |
| refs/bcs | https://github.com/robertpelloni/bcs.git | fd8d7d008474b451de85abdde87e069c3427d8cf |
| refs/bgtk | https://github.com/robertpelloni/bgtk.git | fbb446c9bbe8e200b703b6437d5bc20a064d1392 |
| refs/bobfilez | https://github.com/robertpelloni/bobfilez.git | 55ae87d158918d4f4ee24c1d9f5f92bfd2f7e5e6 |
| refs/bqt | https://github.com/robertpelloni/bqt.git | d0ddf3517913daca8836841614fa70e1b4cdddd4 |
| refs/ftxui | https://github.com/ArthurSonzogni/FTXUI.git | 51cb501b1b755e8d29e82507d6758542dae7142c |
| refs/glint | https://github.com/shadijhade/glint.git | fea4e9d3386ed3a2d57d8be183967238abda8fa1 |
| refs/gwen | https://github.com/robertpelloni/GWEN.git | d4e2ebcc68a4eb456d20993562f47322acd906a4 |
| refs/native-fy | https://github.com/robertpelloni/native-fy.git | f1b1b72ff704c75101615ec11d1027c59fcb579e |
| refs/notcurses | https://github.com/dankamongmen/notcurses.git | 96416359253d88b6cf0d51fa255bf706594cb136 |
| refs/omniaudio | https://github.com/robertpelloni/omniaudio.git | 809314d74ff4454e8c2d7045a3c99951b3396c8e |
| refs/omniinput | https://github.com/robertpelloni/omniinput.git | e1e61ec1dcb7e2cef9289eefbbad22f117465a0a |
| refs/omnimesh | https://github.com/robertpelloni/omnimesh.git | b3ddc792569f591442525e61a219af59f845bf05 |
| refs/ratatui | https://github.com/ratatui/ratatui.git | 87dd4e3b853bd2edc622112243c00deae1f47590 |
| refs/tcell | https://github.com/gdamore/tcell.git | fd2decc29b3c2e093b1024cdf95c999e91b94fa0 |
| refs/textual | https://github.com/Textualize/textual.git | f69e7d783f28bea326823a6a8d03ac7c2f4e6a18 |

## Notes

- The Dec 16, 2026 seam agreement stands: the shell ends at the ShellBridge (interface defined toolkit-side as spec, concrete bindings shell-side); BobCore owns file/data semantics.
- bobsgame-native-bridge is an undesignated candidate ingredient of this layer (registry §5.9) — designation is Robert's call, still open.
## Build instructions

See [BUILDER-PROMPT.md](BUILDER-PROMPT.md). No build has been run; the parked state above governs.

## License

No LICENSE file in this repository as of Dec 29, 2026. Each pinned upstream carries its own license in its own tree; any combination built from this shelf inherits the strictest license among its members.
