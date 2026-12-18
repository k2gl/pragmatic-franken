# Upgrade notes for forks

Templates aren't merged — they're applied. Each release lists the few changes
worth porting into projects built from this skeleton, smallest diff first.
How-to: [`docs/guides/fork-maintenance.md`](docs/guides/fork-maintenance.md).

## Upcoming release

FrankenPHP now includes Mercure 1.0. Port the updated `docker/frankenphp/Caddyfile`
together with the pinned base image. The hub uses the Bolt transport's `path`
configuration and explicitly selects protocol compatibility version 8 for the
existing Symfony Mercure clients and subscription URLs. Set
`MERCURE_TRANSPORT_PATH` if your fork stores its Bolt database at a custom path.
Use a random HMAC secret of at least 32 bytes for deployments. See the upstream
[Mercure 1.0 upgrade guide](https://mercure.rocks/docs/UPGRADE) before migrating
clients and token issuers to the modern protocol.

Reinstall development dependencies to move the test stack to PHPUnit 13 and
Fluent Assertions 13. Review the updated PHPUnit XML configuration and run
`make ci` in your fork.

## v1.1.0

1. **Invariants moved into the core** (ADR-0018). `Task` now has a private
   constructor plus the named constructor `Task::create()`, and its title is a
   `TaskTitle` value object (mapped by a `task_title` Doctrine type — same
   column, no migration). If your fork builds tasks: replace `new Task($title)`
   with `Task::create($title)`; instantiate in factories via Foundry
   `Instantiator::namedConstructor('create')`; read the title as `$task->title->value`.
2. **`*Command` is now pure** — no `#[Assert]`. HTTP input stays validated on the
   `*Request`; an aggregate-less command guards in its constructor
   (`PublishLiveUpdateCommand` rejects a blank `topic`).
3. **Scaffolder** (`dev/create-slice.sh`) now emits a `*Request` DTO +
   `#[MapRequestPayload]` for payload slices; the `*Command` stays flat.

## v1.0.2

Docs compaction (ADRs/guides/AGENTS.md got leaner — re-sync `docs/` if your
fork vendored it) plus one fix from a code-vs-ADR audit:

1. **`TaskCompleted` moved** to `src/Context/Task/Shared/Events/` — an event
   consumed by another bounded context is a context contract, and the move
   keeps the `CompleteTask` slice deletable (ADR-0001, ADR-0011). If your fork
   subscribes to it: update the imports and the routing FQN in
   `config/packages/messenger.yaml`.
2. **`LiveUpdatesController` now validates input** via a `PublishLiveUpdateRequest`
   DTO + `#[MapRequestPayload]` instead of hand-parsing the body (ADR-0016 §4):
   a blank `topic` is now a 422 problem+json instead of a silent publish to `''`.
3. **ADR-0003 §2** no longer contradicts ADR-0016: the input chain is a
   validated `*Request` DTO mapped by the controller into a pure `*Command`.

## v1.0.1

Docs accuracy release — nothing to port. If your fork vendored `docs/guides/`,
re-sync `testing.md`, `worker-mode.md` and `mercure-integration.md`: examples
now match the real conventions (`UnitTestCase`/`ApiTestCase` + `fact()`,
internal `MERCURE_URL` on the private `:3000` hub site, Doctrine-backed async
transport). Optional: remaining `self::assert*` tests moved to `fact()`.

## v1.0.0

The first tagged release. Both waves below are already inside it; the lists
matter for forks cut from pre-release `main` — port newest first.

### Convention alignment

1. **Pint ruleset** (`pint.json`): `new_with_parentheses {named_class:false}`,
   `single_line_empty_body`, `not_operator_with_successor_space`,
   `blank_line_before_statement`, `global_namespace_import`. Run `make lint`
   once, commit the reformat, add the SHA to `.git-blame-ignore-revs`.
2. **Slice anatomy** (ADR-0001): inside `Application/` the handler stays at the
   root; move `*Command`/`*Query` to `Application/Message/`, `*Request`/`*Result`
   and other DTOs to `Application/Dto/` (`git mv` + namespace line + imports).
   If you use `dev/generate-sdk.sh`, port its updated Result regex.
3. **HTTP response contract** (ADR-0016): success bodies wrap in
   `{"data": ...}`; input is a validated `*Request` DTO that the controller
   maps into a pure command. Errors/probes unchanged.
4. **PHPUnit 12**: `phpunit/phpunit ^12`, `k2gl/phpunit-fluent-assertions
   ^12.5`, XSD bump in `phpunit.xml`; replace expectation-less `createMock`
   with `createStub`.
5. **ADR renumbering**: supply-chain ADR is now 0014 (was 0018); new ADRs
   0015 (scheduler), 0016 (HTTP contract), 0017 (parallel agent sessions).
6. **Worker scheduler probe** (`docker/docker-entrypoint.sh`): the worker now
   checks `messenger.transport.scheduler_default` exists before consuming it —
   a fork with zero `#[AsPeriodicTask]` no longer crash-loops with
   `SCHEDULER_ENABLED=true`.
7. **`make test` idempotency**: `make test-db` now drops and recreates the
   test database before migrating — Foundry's schema reset empties the
   migration registry, so a bare re-migrate used to die with
   "relation already exists".
8. **Init fixes** (`dev/init.sh`): prune also removes `TaskFactory` and
   deletes only the example migration; init rewrites the composer description
   and refreshes the `composer.lock` content-hash after the rename.
9. **AGENTS.local.md pattern removed**: machine-local agent settings live in
   `.claude/settings.local.json`; `AGENTS.md` stays the single context file.

### The honesty pass

If your fork predates the honesty pass, port at minimum:

1. **Prod image fixes** (`docker/frankenphp/Dockerfile`): `composer
   dump-autoload --no-dev --classmap-authoritative` in `php_prod`, `COPY bin
   bin/` + `COPY migrations migrations/` + `touch .env`, drop any
   `APP_RUNTIME` override (symfony/runtime 8 drives FrankenPHP natively).
   Add the `prod-image` CI job — it would have caught all of this.
2. **Single env truth**: add `symfony/dotenv`, remove app config duplicated in
   compose `environment:`, bind db/redis ports to loopback with var-driven
   offsets, test DB via `dbname_suffix: '_test'` instead of sqlite.
3. **Probes**: `/healthz` = liveness (no dependency calls), `/ready` =
   readiness (DB+Redis pings); point compose healthcheck, smoke and deploy
   gates at `/ready`.
4. **Messenger transport**: `doctrine://default?auto_setup=true` (the Redis
   DSN required ext-redis that was never installed).
5. **docs lint**: take `dev/check-docs.sh` — it verifies make targets, routes
   and ADR tables against reality on every CI run.
