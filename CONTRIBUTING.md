# Contributing to FerroUI Templates

Project and item templates for [FerroUI](https://github.com/wieslawsoltes/FerroUI).

## Keeping optimizations, guides, and templates in sync

Whenever a binary-size, startup, rendering, or compiler/toolchain optimization lands in
`wieslawsoltes/FerroUI`, contributors must update all three repositories together so scaffolded
projects stay aligned with the latest defaults and shipping techniques:

1. **`wieslawsoltes/FerroUI`**: update `docs/binary-size.md` (or the relevant guide under
   `docs/porting/`), `docs/apps.md`, and `CONTRIBUTING.md`.
2. **`FerroUI/docs`**: update `docs/content/next/performance/size.md`,
   `docs/content/next/performance/build-profiles.md`,
   `docs/content/next/performance/build-speed.md`,
   `docs/content/next/performance/measure.md`, and (for C ABI / language binding updates)
   `docs/content/next/interop/` (plus the active release docs where applicable).
3. **`FerroUI/templates` (this repository)**: update the template manifests (`Cargo.toml`),
   shipping profiles/flags, template `README.md` files, and top-level `README.md` so newly
   generated projects adopt the recommended build settings and documentation automatically.

## Local checks

Run the repository convention checker before opening a pull request:

```sh
python3 scripts/check-conventions.py
```

Conventions enforced by CI:
- No upstream framework names and no emoji.
- Use `ferro_thread_local!`, never `std::thread_local!`.
- Keep all single-crate templates pinned to one exact FerroUI release version.
- Keep shared files (`shared/build.rs`, `shared/theme.rhai`, `shared/LICENSE`) byte-identical
  across every template copy.
