The tools that come with the engine, and what each one is for.

## Launcher

<img src="images/launcher-settings.png" width="760" alt="The launcher's appearance settings">

Keeps projects, engines and plugins in one place and shows this wiki.

- **Projects**: cards with a picture; launch or edit a project
- **Engines**: installed engines and source builds, with their plugins
- **Wiki**: Roadmap, Showcase and Tools from this wiki, pulled with git
- **Settings**: accent, brightness, corners, density, glow and backdrop

## edaxc

The Edax compiler builds every part from its `build.ed`.

- `edaxc build --root=<folder>`: a debug build (hot-reloaded)
- `edaxc build --root=<folder> --mode=release`: an optimized build
- `edaxc run <file>.ed`: build and run a single file

## Hot reload

Debug builds of the engine and the launcher are split into a small starter and a library with all the code. While the program runs, every build of it is loaded into the running process: the next frame runs the new code with the old state. When a type's layout changes, the program restarts by itself with the same arguments.

## The shared style

The launcher and the engine read the same `style.cfg` in the config folder (`~/.config/gluttony/style.cfg` on Linux). Editing it restyles the running launcher.

```
accent = #19E01F
brightness = dark
corners = cut
density = 1.00
glow = 0.35
backdrop = dots
```
