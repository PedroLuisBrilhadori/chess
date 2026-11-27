# chess

A chess game in progress, written in TypeScript. The repository has three layers: a chess domain engine (`src/chess`), a REST API built on Express with a small homemade decorator framework (`src/api` on top of `src/lib`), and a React single-page shell served with server-side rendering (SSR) through Vite middleware (`src/web`). It is a personal learning project — useful as a reference if you want to see how a NestJS-style routing layer (controllers, method/parameter decorators, validation pipes) can be built from scratch on top of plain Express.

## What it does

- **Chess domain** (`src/chess`): `Board`, `Player`, and `Piece` classes model the game. Standard piece classes exist for all six piece types; **only the pawn** has a real `findPositions` implementation (single/double step and diagonal captures) — the other pieces currently return an empty list of moves. `white.ts` and `black.ts` define the starting piece sets, and `Board.outPut()` renders a colored text board to the terminal (`chess.debug.ts` is a runnable smoke script for that).
- **REST API** (`src/api`): two resources, `/api/player` and `/api/board`, with create/find/find-one routes. Controllers are plain classes annotated with `@Get`, `@Post`, `@Body`, `@Query`, `@Param` decorators; a `RouterGenerator` reads the `reflect-metadata` produced by those decorators and registers the Express routes at startup. Request bodies are validated with `class-validator` DTOs through a `ValidationPipe` (including a custom `IsColor` validator for `"black" | "white"`). Repositories are **in-memory arrays** — nothing is persisted yet.
- **Web** (`src/web`): a minimal React 18 app rendered with `renderToString`/`hydrateRoot` and `react-router-dom`. The UI is currently a placeholder; the server side of the SSR pipeline (Express + Vite `middlewareMode`) is what's implemented.

## Stack

- TypeScript (strict mode, experimental decorators)
- Express 4 + cors
- React 18 + react-router-dom 6, served via Vite 4 in middleware mode (SSR)
- `class-validator` / `class-transformer` / `reflect-metadata` for DTO validation and route metadata
- Vitest + `@vitest/coverage-v8` for tests
- `tsx` for development, `tsc` for builds, Yarn lockfile

## Getting started

Requires Node.js (20.x era) and Yarn.

```bash
# install dependencies
yarn install

# run in development (tsx watch + Vite SSR middleware)
yarn dev

# type-check and build with tsc (output in dist/)
yarn build

# run tests (vitest watch mode)
yarn test

# run tests once with coverage
yarn coverage
```

### Environment variables

Configuration is read from a `.env` file (loaded with `dotenv` in `src/main.ts`). See `.env.example`:

| Variable | Purpose |
| --- | --- |
| `PORT` | HTTP port for the API + web server (defaults to `3000`) |

With `yarn dev` running, the API is available under `http://localhost:3000/api` (e.g. `POST /api/board` with `{ "name": "test" }` creates a board with the standard starting pieces) and the SSR page is served from the same server root.

## Project structure

```
src/
├── main.ts        # server entry: Express app + API routes + Vite SSR middleware
├── chess/         # domain: Board, Player, Piece, piece classes, starting setups
├── api/           # controllers, services, repositories, routes, DTOs, decorators
├── lib/           # homemade express framework: RouterGenerator, decorators,
│                  #   validation pipe, error types
└── web/           # React SSR entry points (client/server) and placeholder App
chess.drawio      # UML class diagram of the chess domain
```

## Tests

Vitest is configured at the repository root. The router generator (`src/lib/express`) has unit tests covering route creation for all HTTP verbs and argument resolution for `@Body`, `@Query`, `@Req`, and `@Res`. Engine tests for `Board` are planned (the spec file exists but is still empty).

## License

[MIT](./LICENSE)
