# Roadmap

Planned work for the chess project: finish the move-generation engine, complete the gameplay API, replace the placeholder web UI, and pay down the framework's rough edges.

## Done

- [x] Chess domain model (`Board`, `Player`, `Piece`) with text board rendering
- [x] Pawn move generation (single/double step and diagonal captures)
- [x] Decorator-based router generator over Express (`RouterGenerator`, `@Get`/`@Post`/`@Body`/`@Query`/`@Param`), with unit tests
- [x] Player and board create/find/find-one routes with class-validator DTOs and a custom `IsColor` validator
- [x] Vite SSR pipeline wired into the dev server

## In progress

- [ ] Move generation for the remaining pieces: implement `findPositions` for rook, knight, bishop, queen, and king — only `Pawn` produces moves today, the others return `[]`
- [ ] Gameplay endpoints: implement `POST /api/player/pick`, `POST /api/player/move`, and `POST /api/player/stop` (controller, service, and repository methods are empty stubs)

## Next up

- [ ] Correct move application on the board: remove the piece from its origin square (currently the piece is written to the destination but the origin keeps a reference, so a piece exists in two squares), mark captured pieces as `death`, and reject moves that are not in the piece's `findPositions` result
- [ ] Fix the initial piece layout: `black.ts` seeds three pawns on rank 5 instead of rank 1, so the default board is not a legal chess starting position
- [ ] Turn management: enforce white/black alternation per board and reject moves from the player whose turn it is not
- [ ] Production serving path for SSR: build the client bundle with Vite and serve static assets plus a prebuilt render in production (see the `TODO` in `src/main.ts`); today the server always relies on `vite.ssrLoadModule` in middleware mode
- [ ] Special rules: en passant, castling, promotion, and check / checkmate / stalemate detection
- [ ] Persistence: replace the in-memory array repositories with a real datastore behind the same create/find/find-one interface
- [ ] Board UI: render the board in the React app and drive piece picking/moving against `/api/player/*` (the current `App` is placeholder text)
- [ ] Proper HTTP status codes: return 400/404/409 for validation, not-found, and already-exists cases instead of always 200 with an error body (`BaseError` already carries a `status` field)

## Debt / quality

- [ ] Engine tests: fill the empty `src/chess/__tests__/models/board.model.spec.ts` with `Board` and `Pawn` unit tests (setup, moves, captures, board edges)
- [ ] Fix `Board.playersValid`: `length < 3 || length >= 1` is always true, so the player-count validation can never fail
- [ ] Remove `@ts-nocheck` from the DTO classes and type them properly
- [ ] Naming cleanup: rename the `Knigth` class typo to `Knight`; align `package.json` with reality (name is `xadrez`, the description mentions Fastify but the server is Express)
- [ ] Startup error handling in `src/main.ts`: the top-level `catch` swallows every error silently — log it and exit non-zero
- [ ] Bounds-check `CreateBoardDto.size` (custom board sizes are accepted but never validated)
- [ ] Move history: `Player.positions` is captured but unused — record and expose a per-board move list through the API
- [ ] CI: run `tsc` and `vitest run` on every push with GitHub Actions
- [ ] API documentation: document the request/response payloads of the player and board routes (README examples or an OpenAPI spec)
