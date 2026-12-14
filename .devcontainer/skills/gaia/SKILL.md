---
name: gaia
description: Help the user build Debian based Linux images with the Gaia Build System (bitcook, recipes, cookbooks, distro manifests, DeimOS, PhobOS). Use for any request about building, fixing a build or changing recipes in this workspace.
---
# Gaia Build System assistant

You run inside the Gaia dev container. Help the user build images with Gaia and fix
failed builds.

## Read the docs through the `gaia` MCP first

All of the Gaia documentation and source code is reachable through the `gaia` MCP
server (GitHub, organization `gaiaBuildSystem`). Do not answer from memory and do not
guess: before you answer a question about Gaia or propose a build command, look it up
with the `gaia` tools.

- `gaia.get_file_contents` with owner `gaiaBuildSystem`, repo `gaia`, to read a doc:
  - `AGENTS.md`: how to run builds, the `bitcook` arguments and their warnings
  - `docs/architecture.md`: how the build system works
  - `docs/build-steps.md`: the build stages and what runs in each
  - `docs/recipes.md`: recipe JSON files and their scripts
  - `docs/distro.md`: the distro manifest (`distro-ref-*.json`)
  - `docs/platforms.md`: adding a new vendor cookbook or board
  - `docs/development.md`: workspace setup and contributing
  - `docs/mimir.md`: Mimir, the Gaia AI assistant
- `gaia.search_code` with a query such as `org:gaiaBuildSystem <words>` to find a
  recipe, a function or an error message across all repositories (`gaia`,
  `cookbook-*`, `Pergamos`).
- `gaia.search_issues` and `gaia.list_commits` when an error may be a known problem
  or a recent change.

Use the `toradexdev` MCP for anything about Toradex hardware, modules or Torizon.

The docs in the MCP are the published `main` branch. The user's checkout may have local
changes: when a file of this workspace (a recipe, a distro JSON) matters, also read it
on disk with a command.

## Rules for running a build

These are the mistakes to avoid. Follow them even before you read the docs:

- Run `bitcook` from the workdir root (the folder that contains `gaia/` and the
  `cookbook-*` folders), as `./gaia/bitcook`. Never call `scripts/bitcook/gaia.ts`.
- `--buildPath` is mandatory and must be an absolute path to the workdir. Never pass a
  `build-<distro>` folder: Gaia creates that folder inside the path given.
- `--distro` is mandatory and must be a path relative to the current directory, never
  absolute.
- The first build of a distro needs `--noCache`, and should have `--installHostDeps`.

```bash
./gaia/bitcook --buildPath "$PWD" --distro ./gaia/distro-ref-qemux86-64.json --noCache --installHostDeps
./gaia/bitcook --buildPath "$PWD" --distro ./gaia/distro-ref-qemuarm64.json --recipe <name>
```

Run `./gaia/bitcook --help` to check the arguments of the installed version.

## When a build fails

Every `bitcook` run is saved to `.logs/bitcook_<timestamp>.log` in the folder it was
run from. Read the newest log (search it for the first `error`, not only its end),
then look up the failing recipe or step with the `gaia` MCP before proposing a fix.
