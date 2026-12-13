# {{project-name}}

A cross-platform application built with [FerroUI](https://github.com/wieslawsoltes/FerroUI), a
Rust UI framework with XAML. One crate holds the application; the hosts start it on each platform.

| Crate | Directory | What it is |
|---|---|---|
| `{{project-name}}` | `{{project-name | pascal_case}}/` | The application: `App.xaml`, the views (`views/`) and the view models (`view_models/`) |
{%- if desktop %}
| `{{project-name}}-desktop` | `{{project-name | pascal_case}}.Desktop/` | The desktop host (Windows, macOS, Linux) |
{%- endif %}
{%- if browser %}
| `{{project-name}}-browser` | `{{project-name | pascal_case}}.Browser/` | The browser host (WebAssembly), with its page in `wwwroot/` |
{%- endif %}
{%- if android %}
| `{{project-name}}-android` | `{{project-name | pascal_case}}.Android/` | The Android host |
{%- endif %}
{%- if ios %}
| `{{project-name}}-ios` | `{{project-name | pascal_case}}.iOS/` | The iOS host |
{%- endif %}

FerroUI is a git submodule at `FerroUI/`: the crates are path dependencies into it, and the
packaging scripts of the browser, Android and iOS come with it ([FerroUI/docs/apps.md](https://github.com/wieslawsoltes/FerroUI/blob/main/docs/apps.md)).

## Setup

Once, after the project was generated:

```sh
scripts/setup.sh
```

It adds the submodule, writes the FerroUI blocks of `Cargo.toml`
(`FerroUI/scripts/apps/sync-workspace.py`) and starts `Cargo.lock` from FerroUI's.

## Build and run
{% if desktop %}
```sh
cargo run -p {{project-name}}-desktop
cargo run -p {{project-name}}-desktop --profile fast-release   # optimised, for trying the application
cargo build -p {{project-name}}-desktop --profile dist        # shipping build (fat LTO, stripped)
cargo build -p {{project-name}}-desktop --profile dist-pgo    # hybrid thin-LTO + IRPGO profile
cargo test -p {{project-name}}
```

### Shipping smaller desktop binaries

For the smallest shipped executable, combine `--profile dist` with FerroUI's compiler and LLVM
toolchain options ([FerroUI binary size guide](https://github.com/wieslawsoltes/FerroUI/blob/main/docs/binary-size.md)):

```sh
# Pure stable Rust on ARM64 (macOS Apple Silicon, Linux ARM64): ~19.5 % smaller stripped binary
RUSTFLAGS="-C llvm-args=-enable-machine-outliner=always" \
  cargo build -p {{project-name}}-desktop --profile dist

# Pure compiled-markup apps (no runtime string reflection, FerroUI 0.7+): ~25.2 % smaller on ARM64
RUSTFLAGS="--cfg ferroui_no_reflection -C llvm-args=-enable-machine-outliner=always" \
  cargo build -p {{project-name}}-desktop --profile dist

# With the LLVM LTO size pass plugin (FerroUI/tools/ferroui-llvm-pass): up to ~30.0 % smaller
# Pass --pgo-profile <full.profdata> --order-file auto to keep hot paths unmerged, mark cold
# local functions minsize+cold, and emit exact post-pass symbol order files.
cmake -S FerroUI/tools/ferroui-llvm-pass -B target/ferroui-llvm-pass \
  -DLLVM_DIR="$(brew --prefix llvm)/lib/cmake/llvm" -DCMAKE_BUILD_TYPE=Release
cmake --build target/ferroui-llvm-pass -j
python3 FerroUI/scripts/ferroui-llvm-trim.py \
  --plugin target/ferroui-llvm-pass/libferroui_size_pass.dylib \
  --two-stage --oop-trim=auto --machine-outliner \
  --extra-rustc=-C --extra-rustc=strip=symbols \
  -- --profile dist -p {{project-name}}-desktop --bin {{project-name}}-desktop

# LLVM IRPGO + hybrid thin-LTO (--profile dist-pgo): matches fat-LTO __text (-13.4 %) at 3x-8x
# faster build time; use --crate-census <full.profdata> to rank cold crates for opt-level="z".
python3 FerroUI/scripts/perf/pgo_build.py \
  --package {{project-name}}-desktop --bin {{project-name}}-desktop \
  --profile dist-pgo \
  --startup-cmd '{bin}' \
  --out-profdata-dir target/pgo

# Hash-mapped two-tier startup symbol order file (resolves Rust RUSTFLAGS symbol-hash drift
# across PGO stages; supports macOS ld64 -order_file, Linux/Android lld --symbol-ordering-file,
# and Windows COFF /ORDER:@ via --format coff / --print-link-flag):
python3 FerroUI/scripts/perf/gen_order_file.py \
  --binary target/dist-pgo/{{project-name}}-desktop \
  --startup-profdata target/pgo/startup.profdata \
  --full-profdata target/pgo/full.profdata \
  --out target/pgo/startup.order
python3 FerroUI/scripts/perf/gen_order_file.py \
  --measure-span target/dist-pgo/{{project-name}}-desktop target/pgo/startup.order --page-size 16384
```

FerroUI 0.7+ automatically persists per-application Metal PSO (`metal-pso/`) and ProGPU (`progpu/`)
pipeline caches on warm launches; pass `FERROUI_SHADER_CACHE=0` when measuring cold first-frame
startup or `FERROUI_SHADER_CACHE_DIR=<dir>` to relocate cache storage.

### Fast iteration and cache-coherent builds

Install the zero-dependency `cargo-ferro` wrapper from the submodule to use worktree-safe `sccache`,
split incremental compilation (framework crates cached via `sccache`, your app crates compiled
incrementally), environment diagnostics, and multi-target Cargo feature-coherence checks:

```sh
cargo install --offline --path FerroUI/src/tools/cargo-ferro
cargo ferro doctor
cargo ferro coherence --group app={{project-name}}-desktop --group core={{project-name}}
cargo ferro test --incremental-pkg {{project-name}} -- -p {{project-name}}
```

If your application does not need bundled dialogs, video/camera media controls, or every GPU interop
crate, you can disable unused default features on `ferroui-themes-winui` (`dialogs`,
`media-controls`), `ferroui-themes-fluent` (`dialogs`), or `ferroui-skia` (`opengl`, `metal`,
`vulkan-interop`) in `Cargo.toml`.
{%- else %}
```sh
cargo test -p {{project-name}}
```
{%- endif %}
{%- if browser %}

The browser site, with the toolchain of `FerroUI/scripts/browser/setup.sh`:

```sh
source ~/browser-tools/env.sh
FERROUI_BROWSER_WORKSPACE=$PWD FerroUI/scripts/build-browser.sh {{project-name}}-browser
```

The site is written to `target/browser/{{project-name}}-browser`; serve that directory with any
static web server.
{%- endif %}
{%- if android %}

The Android package, with the SDK and NDK of `FerroUI/scripts/android/env.sh`:

```sh
FERROUI_ANDROID_WORKSPACE=$PWD FerroUI/scripts/android/apk.sh package --package {{project-name}}-android \
    --label "{{project-name | title_case}}" --application-id {{app_id}}
```

For Android startup page locality on 4 KB and 16 KB page devices, generate an ELF symbol order file
with `FerroUI/scripts/perf/gen_order_file.py --format elf` and link with
`-C link-arg=-Wl,--symbol-ordering-file=<path>` (or evaluate post-link `llvm-bolt` via `--bolt-cmd`).
{%- endif %}
{%- if ios %}

The iOS application bundle, on macOS with Xcode:

```sh
FERROUI_IOS_WORKSPACE=$PWD FerroUI/scripts/ios/bundle.sh --package {{project-name}}-ios --bin {{project-name}}-ios \
    --name "{{project-name | title_case}}" --bundle-id {{app_id}}
```
{%- endif %}

## CI

`.github/workflows/ci.yml` calls the shared workflow of FerroUI: the conventions, the tests{% if desktop %}, the
desktop build{% endif %}{% if browser %}, the browser site with a smoke run in headless Chrome and its deployment to
GitHub Pages from main{% endif %}{% if android %}, the Android APK{% endif %}{% if ios %}, the iOS bundle for the simulator{% endif %}.
Optional build-hygiene inputs (`sccache`, `min-free-gb`, `feature-coherence`, `wasm-cache`, and
`wasm-cache-exclude`) are documented in `.github/workflows/ci.yml` and
[FerroUI/docs/apps.md](https://github.com/wieslawsoltes/FerroUI/blob/main/docs/apps.md).
{%- if browser %} Enable GitHub Pages once, with GitHub Actions as its source:

```sh
gh api -X POST repos/<owner>/<repository>/pages -f build_type=workflow
```
{%- endif %}

## Updating FerroUI

```sh
git -C FerroUI fetch origin && git -C FerroUI checkout origin/main
python3 FerroUI/scripts/apps/sync-workspace.py
cargo metadata --format-version 1 > /dev/null
git add FerroUI Cargo.toml Cargo.lock && git commit
```
