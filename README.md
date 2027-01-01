<a id="readme-top"></a>

<div align="center">

<pre>
─────────────────────────────
 B  L  O  O  D  A  R  C  H  Y

</pre>

# 🩸 Bloodarchy

### *Omarchy desktop integration and controls for Blood*

Makes your [Blood](https://github.com/anomalyco/blood) `pkg/ui` app follow your live [Omarchy](https://omarchy.org) desktop.<br/>
Colors, Hyprland rounding, fonts, Lucide icons, and fifteen core controls in one small package.

<br/>

<img width="100%" alt="Bloodarchy showcase window in the Omarchy Nord theme showing panel tabs, segmented controls, zoom buttons, button variants, a filter input, an open select dropdown, badges, and status alerts" src="screenshots/showcase.png" />

<br/>

✨ [What it does](#-what-it-does) • 🚫 [What it does not do](#-what-it-does-not-do) • 🚀 [How to use it](#-how-to-use-it) • 🎨 [Made for Omarchy](#-made-for-omarchy) • 💛 [Thanks](#-thanks) • 📜 [License](#-license)

</div>

---

## ✨ What it does

- 🎨 **Follows your Omarchy theme.** Reads `~/.local/state/omarchy/current/theme/colors.toml` (or legacy `~/.config/omarchy/current`), `theme.name`, and `light.mode`, and builds sRGB surfaces and readable foreground colors.
- 📐 **Matches Hyprland and desktop settings.** Queries `decoration:rounding` over `.socket.sock`, listens for `configreloaded>>` on `.socket2.sock`, and reads `window-opaque.lua`, `window-glassy.lua`, `shell.toml` text scale, and `fc-match` monospace fonts.
- 🔄 **Hot-reloads in place.** `DesktopState` and `HyprlandWatcher` poll eight file stats and the Hyprland socket so theme, font, scale, and corner edits repaint without restarting your app.
- 🧱 **Feeds `pkg/ui` themes.** `Theme.to_ui_theme()` and `Theme.ui_token_theme()` turn the active Omarchy palette into a `ui.Theme` and `ui.tokens.Theme`.
- 🖼️ **Bundles 21 Lucide icons.** `IconAtlas` rasterizes embedded 24×24 stroke SVGs via `pkg/svg` per semantic tone, and `rasterize_svg` handles your own SVGs.
- 🎛️ **Gives you 15 Omarchy controls.** `Context` drives `button`, `dialog_button`, `panel_tab`, `segmented`, `input_field`, `select`, `menu_panel`, `modal_dialog`, `popover`, `badge`, `alert`, `section`, `hdivider`, `vdivider`, and `icon`, alongside `open_with_system` and `choose_folder_dialog`.

<div align="right"><a href="#readme-top">↑ back to top</a></div>

---

## 🚫 What it does not do

Bloodarchy stays small on purpose. Its perimeter ends where application-specific UI begins:

- 🧩 **Not a 50-widget gallery.** It styles the desktop controls `pkg/ui` leaves unstyled and does not replace `ui.kit` or wrap layout primitives. There is no multiline editor, markdown renderer, chart, calendar, or docking layout.
- 🌗 **No theme switcher or theme catalog.** Your window wears your active Omarchy theme. There is no manual Light/Dark toggle and no extra bundled palettes—only the Omarchy default Tokyo Night fallback.
- 🖥️ **Linux and Omarchy only.** Desktop hooks expect Hyprland IPC, `fc-match`, `xdg-open`, and `zenity`. There is no macOS or Windows backend.
- 🧪 **Targets Blood `v0.0.30`.** Blood and `pkg/ui` are pre-1.0, so APIs will move.

<div align="right"><a href="#readme-top">↑ back to top</a></div>

---

## 🚀 How to use it

You need [Blood](https://github.com/anomalyco/blood) `v0.0.30` and a `wgpu-native` v29 build—either installed under `/usr/local` (`include/webgpu/` and `lib/libwgpu_native.so`, which `pkg/ui` searches automatically) or unpacked rootlessly under a prefix (e.g., `~/.local/wgpu-native`) with [bin/wgpu-clang](bin/wgpu-clang) placed at `$prefix/bin/wgpu-clang` and `BLOOD_CC="$prefix/bin/wgpu-clang"` (as documented in Blood's `pkg/ui/README.md`). Headless tests via `./bin/test` do not require `wgpu-native`.

1. **Add the dependency** to your `package.blood` (with `bloodarchy` cloned beside your repo or listed in `workspace.blood`):

```blood
Dep { name: "bloodarchy", source: .Path { path: "../bloodarchy" }, allow_ffi: true }
```

2. **Wire the desktop state** in your event loop: open `DesktopState` and `HyprlandWatcher`, call `load_fonts_once()` and `sync_runner_icons(...)` after frame 1, and poll `omarchy.poll(hypr)` on a timer (see [examples/showcase/src/main.blood](examples/showcase/src/main.blood)).
3. **Draw controls with `Context`** inside your `ui.View` callback:

```blood
let ctx = bloodarchy.Context.from_desktop(app.omarchy, app.zoom, app.icons)

bloodarchy.section(mut v, "sec-actions", "ACTIONS", "", ctx) { mut v =>
    bloodarchy.button(
        mut v, "save", "Save",
        bloodarchy.ButtonOptions { variant: .Primary, icon: .Some(.Check), ..bloodarchy.ButtonOptions {} },
        ctx, .Some(.Save),
    )
}
```

4. **Try the showcase and tests** from a fresh clone:

```bash
git clone https://github.com/314r/bloodarchy.git
cd bloodarchy
blood pkg fetch  # fetch upstream Blood v0.0.30 dependencies
./bin/test       # typecheck, unit and headless UI tests, license check
./bin/demo       # open the interactive showcase (--headless-render out.png for PNG)
```

Run `./bin/licenses` after a dependency change to regenerate [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).

<div align="right"><a href="#readme-top">↑ back to top</a></div>

---

## 🎨 Made for Omarchy

When you switch Omarchy themes, edit Hyprland's `decoration:rounding`, toggle window transparency, or change your monospace font or text scale, Bloodarchy repaints your window a moment later with nothing to restart.

Outside Omarchy it still runs: it falls back to Tokyo Night colors, sharp corners (`0 pt`), and whatever monospace font `fc-match` returns.

<div align="right"><a href="#readme-top">↑ back to top</a></div>

---

## 💛 Thanks

- **[Blood](https://github.com/anomalyco/blood)** by Anomaly provides the language, `pkg/ui`, `pkg/svg`, and `pkg/toml`.
- **[Omarchy](https://omarchy.org)** defines the theme, font, and transparency conventions.
- **[gpui-omarchy](https://github.com/huacnlee/gpui-omarchy)** by Jason Lee inspired the theme, transparency, and desktop-watcher design.
- **[Lucide](https://lucide.dev)** provides the 21 embedded icons.
- The script that writes [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt) is adapted from [Flea](https://github.com/thisisgm/flea)'s.

An independent project, not made or supported by Omarchy or Anomaly; please report bugs here.

<div align="right"><a href="#readme-top">↑ back to top</a></div>

---

## 📜 License

[MIT](LICENSE) © 2026 Pierre Svaert ([314r](https://github.com/314r)). Bloodarchy also uses the components listed in [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt), each under its own license: the embedded Lucide icons keep their ISC/MIT notice in [LICENSES/ISC-lucide.txt](LICENSES/ISC-lucide.txt), and `tools/third-party-licenses` adapts Flea's MIT script.

---

<div align="center">

🩸 🎨 🩸

### 💛 Built on Blood's `pkg/ui`, painted by your Omarchy theme.

</div>
