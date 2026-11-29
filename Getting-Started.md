Everything is built with `edaxc`, the Edax compiler. Each part has a `build.ed` next to its sources.

## Build

```
cd edax_based_engine
edaxc build --root=core/
edaxc build --root=launcher/
./build/launcher/debug/launcher
```

The debug builds are hot-reloaded: leave the launcher running, edit a file, build again, and the new code runs in the open window.

## A first project

- Open the launcher and press **New project**
- Pick a folder, a name and the engine (the source build is found by itself)
- Choose the plugins the project uses on its edit page
- Press **Launch**: the engine starts with the project and its log appears in the console

## Folders

- `core/`: the application the engine starts with
- `plugins/`: one folder per plugin, built as a shared library
- `launcher/`: the launcher
- `build/<target>/<mode>/`: what the builds write
