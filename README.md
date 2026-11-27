# Easydraw

A personal, local-only whiteboard for sketching diagrams with a hand-drawn feel.

Easydraw is a private fork of [Excalidraw](https://github.com/excalidraw/excalidraw)
(MIT), based on upstream commit `dabd83c4aa6b9e42d0dd0a42be62200eb8e3cce9`.
It is not distributed or sold. Cloud collaboration, Excalidraw+ integration,
Sentry, and analytics are disabled through the `.env.*` files.

## Run

```bash
yarn install
yarn start
```

The app opens at http://localhost:3001.

## Checks

```bash
yarn test:typecheck
yarn vitest run
```

## License

MIT. See [LICENSE](LICENSE). The original copyright notice for Excalidraw is
kept as the license requires.
