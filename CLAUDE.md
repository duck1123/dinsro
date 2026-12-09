# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Dinsro is a sats-first personal finance app: a Clojure/ClojureScript full-stack app built on Fulcro + Fulcro RAD, Pathom, XTDB, and mount. It also talks to Bitcoin Core / LND (via bitcoin-s) and Nostr relays. Tooling is driven by Babashka tasks (`bb.edn`). Earthly builds images, and devspace/Tilt deploy to a local k3d cluster. `shell.nix` / `.envrc` (direnv) provide the toolchain. `runbook.md` covers cluster setup.

## Commands

Run `bb tasks` for the full list. Common ones:

- `bb init`: install JS deps (yarn) and warm the Clojure classpath.
- `bb run`: run the server in dev mode (`-M:dev:notebooks:guardrails:dev-main`) at http://localhost:3000. Shadow-cljs UI is at :9630.
- `bb watch-cljs`: watch-compile the cljs builds (`main`, `workspaces`, `notebooks`, `test`).
- `bb test`: Clojure tests through kaocha (`bin/kaocha clj --profile verbose`). `bb test-cljs` runs the browser-based cljs tests.
- Single test namespace or var: `bin/kaocha clj --focus dinsro.queries.currencies-test` or `--focus dinsro.queries.currencies-test/read-record-success`. `tests.edn` sets `:focus-meta [:focus]`, so tagging a test with `^:focus` runs only the focused tests.
- `bb check` / `bb format`: cljfmt check or fix (`src`, `deps.edn`, `shadow-cljs.edn`, using `indentation.edn`).
- `bb kondo`, `bb eastwood`, `bb kibit`; `bb lint` runs all three. `bb ci-local` runs kondo, check, test and eastwood.
- `bb seed`: seed the DB over nREPL. From a REPL: `(dinsro.components.seed/seed-db!)`.
- `bb restart` / `bb dispatch "<form>"`: send forms to the running server's nREPL.
- `bb build-image` / `bb package-jar`: production image (Earthly) or uberjar (`build.clj`).

REPL: `src/dev/user.clj` has `(start)` / `(stop)`, which mount-start with `config/dev.edn`, and `(cljs-repl)`.

## Source layout

`deps.edn` aliases pull in the source roots (see `src/readme.md`):

- `src/main`: the application, both server and client.
- `src/shared`: code used by both Babashka tasks and the app, such as Helm value generation (`dinsro.helm.*`) and site config.
- `src/babashka`: code used only by bb tasks (`dinsro.commands`).
- `src/test`: tests for main. `src/shared-test` holds tests for shared code.
- `src/dev`, `src/prod`, `src/dispatch`, `src/notebooks` (Clerk), `src/notebook-utils`, `src/shared-cards` (Clerk devcards).
- Config lives in `src/main/config/{defaults,dev,prod}.edn`. Deployment/site settings live in `site-defaults.edn` (read by `dinsro.site`). The Helm charts are in `resources/helm`.

## Architecture: per-entity layering

Each domain entity (e.g. `currencies`, `accounts`, `core.wallets`, `ln.nodes`, `nostr.events`) is split across parallel namespaces under `src/main/dinsro/`. The `core`, `ln` and `nostr` subdirectories group Bitcoin Core, Lightning and Nostr entities. Adding or changing an entity usually means touching several of these (described in `src/main/dinsro/readme.org`):

- `model/` (cljc): RAD attributes and specs, the source of truth for the entity. A model may only depend on its parent models.
- `options/` (cljc): short aliases for model attribute keys (`o.currencies/name` → `::m.currencies/name`).
- `queries/` (clj): low-level XTDB access (`create-record`, `read-record`, `index-ids`, …).
- `actions/` (clj): server-side operations on state, built on queries and external clients.
- `joins/` (cljc): Pathom resolvers for computed or relational attributes. They may access all models, actions and parent joins.
- `mutations/` (cljc): the cljs side describes the client mutation, and the clj side registers the server mutation and delegates to `processors/`.
- `processors/` (clj): process mutation params, call actions, and shape the response per the `responses/` specs. Uses the `dinsro.mutations` (`mu/`) status and error helpers.
- `responses/` (cljc): specs and query-only components for mutation requests and responses.
- `handlers/` (cljs): client handling of mutation responses.
- `ui/` (cljc): Fulcro RAD reports, forms and components.
- `mocks/`: generators for test fixtures (`dinsro.mocks`).

Aggregator namespaces must be updated when you add an entity: `dinsro.model` (collects all attributes and resolvers), `dinsro.ui`, `dinsro.mutations`, `dinsro.joins`, and `dinsro.queries`.

Namespace alias conventions are consistent throughout: `m.` model, `o.` options, `q.` queries, `a.` actions, `j.` joins, `mu` mutations, `r.` responses, `u.` ui, with sub-prefixes like `m.c.` (core), `m.ln.`, and `m.n.` (nostr).

Runtime: `dinsro.core` is the server entrypoint and uses mount components in `components/` (config, xtdb, server, nrepl, parser, seed, …). `dinsro.client` is the cljs entrypoint. Logging uses `lambdaisland.glogc` (`log/info :event/key {...}`).

## Testing conventions

Clojure tests use `clojure.test` with `fulcro-spec` (`assertions`, `=>`, `=check=>`). DB tests wrap each test in `(use-fixtures :each (fn [f] (th/start-db f schemata)))` from `dinsro.test-helpers`, and generate data with `ds/gen-key` (`dinsro.specs`) and `dinsro.mocks`.
