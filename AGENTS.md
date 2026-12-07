## Hueometry

A colour-sorting puzzle for Omarchy 4.5+. `docs/plan.md` is the design;
`docs/decisions.md` overrides it where they differ.

### Layers

- The Bend engine (`engine/*.bend`) owns every rule: legal moves, undo,
  victory, generation. It imports only Base, other engine files and
  `SPEC.bend`, never anything about layout, theme or platform.
- QML (`qml/Hueometry/`) draws the state the engine returns. It never decides
  whether a move is legal; legal-target highlights come from the engine.
- The shared QML module imports nothing from Quickshell or the Omarchy shell.
  Host services (storage, quit, fullscreen, language) come through the `Host`
  object that `src/` (standalone app) or `plugin/` (shell plugin) provides.
- Saves go to `$XDG_DATA_HOME/hueometry` and `$XDG_CONFIG_HOME/hueometry`,
  never inside the plugin folder: the shell reloads a plugin on any write
  there.

### Laws

- `LAWS.bend` and `SPEC.bend` are the owner's specification. Change them only
  when the owner asks, and put a `Laws-Change: <reason>` trailer on the
  commit; `bin/check` fails otherwise. Merge pull requests with a merge
  commit; a squash merge must end its message with that trailer. Never weaken, delete or trivialise a
  law, or change gameplay, to make a proof pass. Report a law you cannot
  prove instead.
- No `@unsafe`, `def f?` or foreign code in anything `PROOF.bend` reaches:
  `--verdict` rejects it.

### Commands

- `bin/setup` installs the pinned Bend and Lean into your home folder.
- `bin/proof` runs `bend PROOF.bend --verdict`; it must print ALL PROOFS
  CHECK. Run it after any change under `engine/` or to a `.bend` file.
- `bin/engine` rebuilds `qml/Hueometry/js/engine.mjs` from `engine/api.bend`.
  Commit the result; never edit that file by hand. Only
  `qml/Hueometry/js/rules.mjs` imports it.
- `bin/levels` rebuilds the level pack (`qml/Hueometry/js/levels.mjs`,
  `free.mjs`; about half an hour) and `bin/audio` the sounds
  (`qml/Hueometry/sounds/`). Commit their output; credit new assets in
  `ASSETS.md`.
- `bin/build` builds the app, `bin/install` installs it as a package,
  `bin/plugin` assembles the shell plugin in `dist/plugin`.
- Qt's JavaScript engine has no object spread; every component of
  `qml/Hueometry` must be listed in its `qmldir` (Quickshell needs it).
- `bin/check` runs everything CI runs. Run it before every commit you push.
