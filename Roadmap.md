What the engine can do today, and the order the rest comes in. Ticked items are done.

## 0.1 · Foundation

- [x] Application: arguments, log session, thread pool, a dedicated io thread
- [x] Plugins: discovery, phases (pre_init to final_cleanup), reload while running
- [x] Events: a router that plugins post to and subscribe through
- [x] Launcher: projects, engines, plugins and the wiki in one window
- [x] Hot reload of the engine and the launcher in debug builds
- [x] One UI style shared by the launcher and the engine (`style.cfg`)

## 0.2 · A window and a frame

- [ ] Window and input owned by the application
- [ ] A game loop plugin instead of the loop in core
- [ ] The engine reads `style.cfg` and the project's plugin list
- [ ] Settings files for the engine

## 0.3 · Drawing

- [ ] A 2D renderer: sprites, text and shapes
- [ ] Scenes made of ECS entities
- [ ] An editor window built with the styled UI

## Later

- [ ] A 3D renderer
- [ ] Audio
- [ ] A plugin marketplace in the launcher

---

> Ideas and changes go into the issues first; this page lists what is decided.
