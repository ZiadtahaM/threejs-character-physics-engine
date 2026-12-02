# Three.js Character Physics Engine

**Live demo:** https://ziadtaham.github.io/threejs-character-physics-engine/

An experimental browser-based character and physics scene built with **Three.js**, **Rapier 3D**, Vite, and a small modular application structure. The project focuses on the connection between real-time rendering, keyboard input, a controllable box-character mesh, scene entities, and physics-to-render synchronization.

> This repository is a learning/prototype project. It is not presented as a complete game, production physics engine, or hosted service.

## What is in the source

| Area | Source evidence |
|---|---|
| Application shell | `src/App/App.js`, `Renderer.js`, `Camera.js`, resize and frame-loop utilities |
| Character behavior | `src/App/World/Character.js` creates and updates the controllable character mesh |
| Physics bridge | `src/App/World/Physics.js` maps rigid-body transforms back to Three.js meshes |
| World composition | `World.js` and `Environment.js` hold scene-level setup |
| Input | `src/App/UI/InputController.js` listens for keyboard press and release events |
| State and assets | Lightweight store utilities and the asset loader/store modules |

## Local development

Use a current Node.js LTS release.

```bash
npm install
npm run dev
```

Create a static production build with:

```bash
npm run build
```

Vite provides `npm run preview` for checking the generated bundle locally.

## Engineering notes

The project uses `@dimforge/rapier3d`, Three.js, Tweakpane, Zustand, and the Vite WASM/top-level-await plugins declared in `package.json`. Physics and rendering are intentionally separated into modules so scene behavior can evolve without placing all orchestration in a single entry file.

For a commercial evolution, add automated build checks, explicit keyboard accessibility guidance, mobile controls, loading/error handling for assets, performance budgets, and attribution/licensing verification for every redistributed texture or model.

## Security and deployment boundary

This is a static client project. Do not place API keys, database credentials, or user data in the bundle. Deploy only the generated static output, serve assets over HTTPS, and review third-party asset licenses before publication.

## License

No license file is currently included. Obtain the maintainer’s permission before reuse beyond the repository’s intended portfolio and educational context.
