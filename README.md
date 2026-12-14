<p align="center">
  <img src="docs/logo-centered.svg" width="481" alt="War Thunder HUD">
</p>

<h3 align="center">Your HUD. Your rules. Your Linux.</h3>

<p align="center">
  A scriptable, click-through telemetry overlay for War Thunder, written in Rust.<br>
  Open source, native Wayland, and no hands inside the game.
</p>

<p align="center">
  <a href="https://www.rust-lang.org/"><img src="https://img.shields.io/badge/Rust-000000?style=flat-square&amp;logo=rust&amp;logoColor=white" alt="Rust" height="20"></a>
  <a href="https://wayland.freedesktop.org/"><img src="https://img.shields.io/badge/Wayland-Linux-555555?style=flat-square" alt="Wayland" height="20"></a>
  <a href="https://github.com/Sanceilaks/wt_overlay_linux/releases/latest"><img src="https://img.shields.io/github/v/release/Sanceilaks/wt_overlay_linux?style=flat-square" alt="Latest release" height="20"></a>
  <a href="https://github.com/Sanceilaks/wt_overlay_linux/actions/workflows/rust.yml"><img src="https://img.shields.io/github/actions/workflow/status/Sanceilaks/wt_overlay_linux/rust.yml?branch=master&amp;style=flat-square" alt="Rust CI" height="20"></a>
  <a href="https://github.com/Sanceilaks/wt_overlay_linux/blob/master/LICENSE"><img src="https://img.shields.io/github/license/Sanceilaks/wt_overlay_linux?style=flat-square" alt="License: WTFPL" height="20"></a>
  <a href="https://github.com/Sanceilaks/made-in-russia-badge"><img src="https://raw.githubusercontent.com/Sanceilaks/made-in-russia-badge/main/badges/signal.svg" alt="Made in Russia" height="20"></a>
</p>

<p align="center">
  <strong>English</strong> · <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <a href="#-features">Features</a> ·
  <a href="#-quick-start">Quick start</a> ·
  <a href="#-script-it">Script it</a> ·
  <a href="SCRIPTING.md">Scripting API</a>
</p>

<p align="center">
  <img width="800" alt="Screenshot of the overlay" src="https://github.com/user-attachments/assets/4594740f-8089-44ee-be57-ac49feef7d0e" />
</p>

## 🤔 Why does this exist?

The usual War Thunder overlays are closed-source Windows programs. Linux pilots deserve nice things too, preferably ones they can read, change, and break themselves.

## ✨ Features

- 🎯 **Stays out of your way.** A transparent, click-through overlay on the monitor you choose.
- 🙅 **No injection.** It only reads the telemetry the game itself serves on `127.0.0.1:8111`.
- 🧠 **Programmable, not just configurable.** Metrics, visibility and warnings are Scheme scripts.
- 🔥 **Hot reload.** Save the script and see it in battle. A broken edit keeps the last working HUD on screen.
- 📈 **Remembers the recent past.** Up to 30 seconds of history for trends, rates and "you are losing speed fast" warnings.
- 🎨 **Looks how you like.** Colors, sizes, shadows, blinking and smooth color gradients.
- 🧪 **No game required.** A telemetry mock lets you build your HUD from the couch.

## 📜 Script it

A G-load readout that turns red when you pull too hard:

```scheme
(define danger
  (style (foreground "#ff3030") (font-weight 'bold) (blink-hz 3)))

(define (build-hud t)
  (let ((g (telemetry t 'overload-g)))
    (if (number? g)
        (list
          (text 'g-load (slot 'crosshair-left)
            (value (format-value "G " g 1 ""))
            (text-style (if (> g 8) danger (style)))))
        '())))
```

**Don't speak Scheme?** Neither do most pilots. Give [`SCRIPTING.md`](SCRIPTING.md) to your favourite LLM, describe the metric you want, and paste the result into `hud.scm`.

## ⚡ Quick start

Get the Linux x86_64 archive and its SHA-256 checksum from the [latest release](https://github.com/Sanceilaks/wt_overlay_linux/releases/latest). Download both files into the same directory, then:

```bash
sha256sum -c wt-overlay-linux-x86_64-unknown-linux-gnu.tar.gz.sha256
tar -xzf wt-overlay-linux-x86_64-unknown-linux-gnu.tar.gz
cd wt-overlay-linux
cp config.example.toml config.toml
cp hud.example.scm hud.scm
wayland-info
$EDITOR config.toml
./wt-overlay-linux config.toml
```

Set the correct Wayland output name in the config before launching. The compositor requirements below apply to the release binary too.

## 🧰 Requirements

- Linux/Wayland compositor with `zwlr_layer_shell_v1`. See [Compositor Support](https://wayland.app/protocols/wlr-layer-shell-unstable-v1#compositor-support).
- A working Vulkan or OpenGL wgpu backend.
- Rust toolchain for building from source.
- `wayland-info` is useful for finding the exact output name.

## 🔨 Build from source

```bash
cargo build --locked --release
cp config.example.toml config.toml
cp hud.example.scm hud.scm
wayland-info                 # find names such as DP-1 or HDMI-A-1
$EDITOR config.toml
./target/release/wt-overlay-linux config.toml
```

Start order does not matter: the process remains alive while War Thunder is not
running and reconnects through its telemetry polling loop. Set `RUST_LOG=debug`
for additional diagnostics.

## 🧪 Test without War Thunder

Start the standalone mock in one terminal:

```bash
cargo run --example telemetry_mock
```

It listens only on `127.0.0.1:8111` and serves dynamic `/state` and
`/indicators` responses. AoA periodically crosses the example script warning
threshold, so color and blinking can be checked too. In another terminal, run
the HUD with the normal configuration:

```bash
cp config.example.toml config.toml
cp hud.example.scm hud.scm
# Set the real Wayland output name in config.toml first.
cargo run -- config.toml
```

Stop the mock with Ctrl+C before starting War Thunder because both use port
8111.

`config.toml` contains operational settings and requires a restart when changed.
The script path is resolved relative to the config file. `hud.scm` is watched and
hot-reloaded; an invalid edit leaves the last valid program and scene active.

## 🛠️ Development

On Debian/Ubuntu, the CI build installs `pkg-config` and `libwayland-dev`. Use the equivalent packages on other distributions.

```bash
cargo fmt --all -- --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked --all-targets
```

## 📄 License

[WTFPL](LICENSE). Embedded Noto Sans fonts have their [own license](assets/fonts/LICENSE-Noto.txt). The renderer embeds Noto Sans, so Cyrillic works out of the box.
