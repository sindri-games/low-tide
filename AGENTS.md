# Low Tide

Sindri's moving-home genre showcase: a top-down game about a crawler laid out
room by room, driven across a drained seabed ahead of the returning sea. It is
where a walkable world riding a moving, turning parent is proven, and a
top-down game on the engine's generated voxel terrain. Read README.md for how
to play and run it.

- The game is scene data, prefabs and Decay in `assets/`. Keep gameplay there;
  the Rust crate is only the headless test harness and holds no game code.
- Textures and the scene layout are made by the scripts in `art/`. Change the
  script and re-run it rather than editing what it writes.
- Build against the engine commit in `.sindri-engine`. Move it only with
  `python3 tools/pin_engine.py <commit>`, which updates Cargo.toml too.
- Before pushing, run `cargo test`, and with the engine's tools at the pinned
  commit, `decay-lsp --check .` and `sindri project check .` (see README.md).
- For engine behaviour, Decay and the scene format, read the engine's
  `AGENTS.md`, `docs/scripting.md` and `decay/LANGUAGE.md` at the pinned commit.
- A gap Low Tide finds is closed in vardirhq/sindri-engine, generally, never
  shaped around this game. Then move the pin.
