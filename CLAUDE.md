# SpotHub FPV — working notes

A private hangar and build log for FPV quads, with a public read-only face
planned. Single user for now (Google sign-in, allowlisted by env var), designed
so opening it to more users is one config change.

Product scope, architecture notes and the ticket board live in **Notion under
"SpotHub FPV"**. Read those before making scope decisions; this file covers how
the code is put together.

## Stack

Nx 23.2 · Angular 22.1.4 · NestJS 11 · PostgreSQL + Prisma 6.19 · Node 22.

```
apps/api        NestJS
apps/client     Angular
libs/shared     zod contracts + types used by BOTH sides  (@spothub/shared)
prisma/         schema + migrations
```

The API is one folder per bounded context, each with an `index.ts` that is its
whole public surface:

```
apps/api/src/
  app/  common/  config/  prisma/  storage/  jobs/  youtube/   infrastructure
  auth/  users/                              sign-in and accounts
  builds/  build-parts/  repairs/  configs/  build-videos/  the hangar
  parts/                                     inventory (catalogue, units, sources)
  media/                                     build photos
  flights/                                   the logbook: flights, sessions
  flight-logs/                               log import, a reader per format
  spots/                                     flying spots on a map
  comments/                                  questions and replies on spots, builds and posts
  posts/                                     the blog: posts pilots write about their builds
  likes/                                     hearts on posts and builds
  reports/                                   pilots flagging a post or comment for an admin
  blocks/                                    one pilot keeping another away from what they own
  settings/                                  what an admin changes on the Admin page
  health/
```

## Conventions — follow these, they are deliberate

**Contracts live once, in `libs/shared`, as zod schemas.** The API validates
through `ZodValidationPipe`; the client builds its forms from the same schemas'
inferred types. Never define a request shape in two places. Do not introduce
class-validator — it would reintroduce the drift this avoids.

**The domain must not import Prisma.** Services and repository contracts speak
`UserEntity` / `BuildEntity` / `RefreshTokenEntity`. Only a
`prisma-*.repository.ts`, a file under a `repositories/` folder, and
`PrismaService` may import `@prisma/client`, and `no-restricted-imports` now
enforces it rather than discipline. If you find yourself importing a Prisma
type into a service, add an entity instead.

**Repository contracts are abstract classes, not interfaces**, so they double
as Nest injection tokens:

```ts
{ provide: BuildsRepository, useClass: PrismaBuildsRepository }
```

No string tokens anywhere in this codebase.

**One bounded context per API module**, and **a folder only once a kind has two
or more files**. A module with one controller keeps `foo.controller.ts` flat at
the module root; a module with four groups them under `controllers/`. Do not
create a folder in anticipation of a second file — most modules here are small
and stay flat:

```
builds/                          parts/
  abstract/builds.repository.ts    abstract/     4 files
  build.entity.ts                  controllers/  4 files
  builds.controller.ts             entities/     3 files
  builds.mapper.ts                 mappers/      3 files
  builds.module.ts                 repositories/ 4 files
  builds.service.ts                services/     4 files
  index.ts                         parts.facade.impl.ts
  prisma-builds.repository.ts      parts.module.ts
                                   index.ts
```

`abstract/` is the one exception and is always a folder, even for a single
contract: it marks the module's contract surface — the abstract repository and
facade classes that are also the DI tokens — rather than being another pile of
implementation files.

`common/`, `config/`, `prisma/`, `storage/`, `jobs/`, `youtube/` and `app/` are
infrastructure, not feature modules, and keep their own shape.

**Object storage and the job queue are infrastructure, not features.**
`StorageGateway` (presign, get, put) began inside `media` and moved to
`storage/` when flight logs needed the same presigned rails — a port private to
one feature could only have been shared through that feature's facade, which
would have made `media` everyone's storage service. `JobQueue` runs anything
too slow for a request: the request enqueues and answers 202, and a worker in
the API process claims rows from the `jobs` table with `FOR UPDATE SKIP
LOCKED`, retrying with backoff and reclaiming a lock left by a process that
died. A module registers its handlers in `onModuleInit`; the worker starts on
application bootstrap, so no job can run before its handler exists. No Redis:
at a handful of jobs a day a table does everything a broker would, and ships
as a migration rather than another container to run and back up.

**A module's `index.ts` is its entire public API.** Cross-module imports name
the barrel (`../../repairs`), never a file inside it. `no-restricted-imports`
in `apps/api/eslint.config.mjs` enforces this against a **closed list of
top-level folder names — add your folder to that list when you add one**, or
the boundary silently does not apply to it. The barrel is imported only from
outside the module: no file inside `parts/` may import `'../index'`, which is
what keeps NestJS decorator evaluation out of a circular load.

**No module may inject another module's repository or service.** Cross-module
needs go through a facade — an abstract class in the owning module's
`abstract/`, implemented alongside it, bound with
`{ provide: RepairsFacade, useClass: RepairsFacadeImpl }` and the only entry in
that module's `exports`. There are eleven: `UsersFacade` and `SettingsFacade` (both consumed by auth),
`PartsFacade` and `RepairsFacade` (both consumed by build-parts),
`FlightsFacade` (consumed by flight-logs), `SpotsFacade` (consumed by
comments), `BuildsFacade` (consumed by comments and posts), `LikesFacade`
(consumed by builds and posts), `PostsFacade` (consumed by comments and
reports), `CommentsFacade` (consumed by reports) and `BlocksFacade` (consumed by
comments). A facade
answers in DTOs, not entities, so a consumer is coupled only to the contract in
`libs/shared` that both sides of the wire already share.

The graph is acyclic by construction — `auth → users`, `build-parts → parts`,
`build-parts → repairs`, everything → `common`/`config`/`prisma` — so there is
no `forwardRef()` in this codebase and there should never be one. If you find
yourself reaching for one, the edge is pointing the wrong way. `build_parts`
owns the `repairId` column, which is why linking an install to a repair is a
build-parts write that _asks_ repairs whether the repair is real, rather than a
repairs write into somebody else's table.

**That rule is about TypeScript and DI, not about SQL.** `where: { buildId,
build: { ownerId } }` and `_count.installs` are joins inside a module's own
repository and they stay. Routing them through a facade would cost a round trip
and — worse — move the owner predicate out of the `updateMany`, which is
precisely the cross-tenant write the ownership convention makes inexpressible.

**Ownership lives in the method signature.** Every repository method takes
`ownerId` first. Updates and deletes go through `updateMany` / `deleteMany`
scoped by owner, so a cross-tenant write is not expressible. Keep this pattern
for every new entity — it is why multi-user needs no data-layer change.

**Routes are guarded by default.** `JwtAuthGuard` is a global `APP_GUARD`;
opting out is an explicit `@Public()`. Never guard routes individually.

**Angular is modern and zoneless.** Standalone components with `OnPush`,
`inject()` rather than constructor injection, signals for state, `@if` / `@for`
control flow, lazy-loaded routes. No `NgModule`s, no `zone.js`, no
constructor-injected services in components.

**Client state goes in a signal-backed store** (`BuildsStore` is the pattern),
not in components. Components read signals and call intents; only the API
service touches `HttpClient`. No NgRx: the signal store already does that job
without actions, reducers or effects.

**Every component is three files** — `foo.ts`, `foo.html`, `foo.scss`, wired
with `templateUrl` and `styleUrl`. Never inline `template:` or `styles:`.

**Containers and presenters are separate directories.** Containers inject the
store, own side effects, navigation and notifications, and render almost no
markup. Presenters take `input()`s, emit `output()`s, inject nothing stateful
and hold no application state — which is what lets them serve the V4 public
build pages, where there is no store behind them.

**One bounded context per client feature, mirroring the API split.** The
hangar used to be one `features/builds/` folder holding five contexts —
builds, build-parts, repairs, configs and photos — each already with its own
`*.api.ts` / `*.store.ts` pair that never called another's. That was a
discoverability problem, not a coupling bug: nothing enforced the split, so it
took reading file prefixes to tell "everything about repairs" apart from
"everything about builds". Split into five feature folders:

```
features/
  builds/       builds.api/store, build-status, containers (list, form, detail), build-card + build-form presenters
  build-parts/  build-parts.api/store, install-part-form + installed-parts-list presenters
  repairs/      repairs.api/store, repair-cause, repair-form + repair-timeline presenters
  configs/      configs.api/store, config-diff, config-compare.page container, config-list/-diff-view/-paste-form presenters
  photos/       photos.api/store, photo-gallery presenter
  build-videos/ build-videos.api/store, build-video-form + build-video-list presenters
  parts/        catalogue, units, sources
  flights/      flights.api/store, chart-scale, flights.page container + flight-grid, session-flights/flight-bulk-bar/flight-trends/flight-map/flight-timeline presenters
  flight-logs/  flight-logs.api/store (the upload state machine), log-import-panel presenter
  spots/        spots.api/store, spot-style, containers (list + map, form, detail), spot-map/-card/-details/-form presenters
  comments/     comments.api/store, comments-section container, comment-form + questions presenters (dropped into the spot, build and post pages)
  posts/        posts.api/store/resolvers, containers (blog, post, my posts, form), post-card + post-form presenters
  likes/        likes.api, like-button container (dropped into the post and build pages)
  reports/      reports.api, report-button container (the post page), report-form presenter (also under each comment)
  blocks/       blocks.api/store, blocked-pilots presenter (on /account; Block itself is under each comment)
  admin/        admin.api/store, admin.page container + sign-up-settings presenter
```

`build-detail.page.ts` stays in `builds/containers/` and imports the other
four as a composition root — the same relationship the API's `build-parts`
module has with `PartsFacade` / `RepairsFacade`. Nothing else changes: routes,
API calls and behaviour are identical, and no facade or DI boundary is needed
here, because a client store never reaches into another's HTTP calls the way
an API repository could reach into another module's table.

**The selector prefix is `sh-`**, set in `apps/client/eslint.config.mjs` and
the `prefix` field of `apps/client/project.json`. The root component is
`sh-root`.

## Shared UI components

**Reusable pieces live in `apps/client/src/app/core/components/`, and a
feature reaches for them before writing its own.** They are presenters: inputs
in, outputs out, no store.

- **`sh-section`** — every titled region of a page. Collapsible from its
  heading (`aria-expanded`), remembers the fold per viewer when given a
  `storageKey`, shows a count badge, and projects header actions through
  `[shSectionActions]`. Its body is hidden rather than destroyed, so a
  half-typed form survives being folded.
- **Forms are asked for, never shown by default.** A section with `addLabel`
  gets an Add button bound to `[(adding)]`; the container renders the form only
  while that is true, and closes it after a successful save (the fit-a-part
  form stays open, because fitting several parts in a sitting is normal).
- **`sh-autocomplete`** — the app's only dropdown. There is no `mat-select`
  left, and a new one should not appear. Works with `formControlName`,
  `ngModel` or plain `[value]`/`(valueChange)`; `emptyLabel` offers a null
  choice, `compact` gives a 40px field for a list row. It registers itself as
  its control's value accessor through `NgControl`, the way `MatSelect` does —
  not through an `NG_VALUE_ACCESSOR` provider, which would need `forwardRef`.
- **`sh-date-field`** — every date in the app: a Material datepicker that a
  click anywhere in the field opens, still typeable. Its value is the ISO day
  the contracts speak (`2026-04-01`, or `''` when empty), so no form converts
  anything; the `Date` the picker needs never leaves it. Registers itself
  through `NgControl` like `sh-autocomplete`. A plain `type="date"` input
  should not reappear. `iso-date.ts` beside it holds `toIsoDate`,
  `fromIsoDate` and `localToday` — local, never `toISOString().slice(0, 10)`,
  which gives UTC's day and in Ukraine says yesterday until 02:00.
- **`ChoiceOption<T>` + `choicesFrom()`** — `{ value, label, icon?, hint? }`,
  built once from an enum and its label map and handed to either the
  autocomplete or the chips.
- **`sh-filter-chips`** — a single-choice chip row with "All" first; `null`
  means no filter.
- **`sh-grid-toolbar` + `gridView()`** — search, a projected filter slot, sort
  buttons (a second click reverses), and an "N of M" count. A grid declares a
  `GridSpec` (what the search box matches, how each key sorts) beside its
  component and keeps a `GridState` — view state, so a presenter may own one.
  Empty values sort last in both directions. Every list that can grow gets
  one: components, history, repairs, captures, parts, builds.

## Styling

**Layout and our own elements are Tailwind utilities in the template; a
component's `.scss` holds only what a utility cannot do.** Tailwind v4 runs
through `@tailwindcss/postcss` (`apps/client/.postcssrc.json`), set up in
`apps/client/src/styles/tailwind.css`. The look follows Betaflight: amber
(`#ffbb00`) headings and actions on neutral grey, Open Sans self-hosted from
`@fontsource-variable/open-sans`, light and dark themes toggled in the toolbar
by `ThemeStore` (`core/theme/`). **No font comes from Google**: Material
Icons, which `<mat-icon>` needs, is bundled from the `material-icons` package
(filled set only) through `project.json`'s styles. It was a Google Fonts link
until the site went public, which handed every visitor's address to Google
on every page. The mark — a
prop mid-spin, amber on a dark tile with a faint ring so its edge holds on a
dark page — is `public/favicon.svg`, and it is the one source: the toolbar
(beside the name, alone on a phone) and the login card use it as it is, and
`node scripts/render-icons.mjs` renders `favicon.ico`, `apple-touch-icon.png`
and `logo.png` (the publisher logo in a post's structured data) from it.
`share.jpg` is a photo with the mark composited in once; change the mark and
that image needs redoing by hand.

The rules that keep Tailwind and Angular Material from fighting:

- **No preflight.** `tailwind.css` imports only `theme` and `utilities`;
  preflight would reset Material's own elements.
- **Cascade layers decide who wins, not specificity.** `styles.scss` declares
  `@layer theme, base, components, utilities;` first. Element defaults (`h1`,
  `h2`, `a`, `body`) sit in `@layer base`, so a utility beats them. Material's
  styles are unlayered, so they beat every utility — which means **an override
  of a Material component's internals cannot be a utility.** It stays in the
  component's `.scss` (the card's severity stripe, the compact form
  field, the icon buttons laid over a photo).
- **Colours are Material's tokens, aliased.** `bg-surface`, `text-muted`,
  `text-primary`, `border-outline-variant` and the rest are `@theme inline`
  aliases for `--mat-sys-*`, so a utility and a Material component can never
  disagree, and both flip with `color-scheme`. That is why nothing needs a
  `dark:` variant — reach for one only for something Material has no token
  for.
- **Status colours are tones**: `tone-go|stop|work|ready|idle` set `--tone` and
  `--tone-surface`, read by `text-(--tone)`, `bg-(--tone-surface)`,
  `border-l-(--tone)`. They are safelisted in `tailwind.css` because templates
  build the class at runtime (`tone-{{ style.tone }}`).
- **Icon sizes are `icon-xs|sm|md`**, global and unlayered in `styles.scss`,
  because MatIcon injects its own 24px rule at runtime. A `size-*` utility on
  a `mat-icon` silently loses. Icons inside Material buttons keep Material's
  size.
- **A utility that sets `display` loses on a Material host element** (`hidden`
  on a `mat-icon`, for one). Put it on a wrapper.
- **The Material palette is generated, never hand-edited.** Regenerate
  `styles/_theme-colors.scss` with the command in the comment above
  `mat.theme()` in `styles.scss`. The neutral seeds must stay grey: left to
  derive from the amber, every surface and field turns tan. Pass the
  directory **with a trailing slash** — without it the schematic writes
  `src/styles_theme-colors.scss` beside the folder.
- **Old class names can collide with utilities.** `block`, `grid`, `hidden`,
  `row`-style names that were once component classes now mean something
  globally; do not reintroduce one as a private class name.

## Gotchas

- **Prisma is pinned to `^6` on purpose.** `latest` resolves to an 8.0 release
  candidate with a reworked CLI that has no `generate` or `migrate`. Do not
  bump it. Its own audit findings (`@prisma/config` → `deepmerge-ts`, stack
  exhaustion merging recursive objects) are fixed only in 7 and are accepted:
  only Prisma's own config is ever merged, never anything a visitor sends.
- **Angular 22.2 needs Node 22.22.3 or newer** (`engines` on `@angular/build`).
  On an older Node 22 the production build fails while extracting routes with
  `Cannot read properties of undefined (reading 'exports')`, thrown from
  Node's own `esm/translators` — nothing in the app. CI and both images take
  the newest Node 22 and are unaffected; update Node on a dev machine.
- **The initial bundle's hard limit is 1.05 MB**, raised from 1 MB when
  Angular 22.2 re-split the bundle and the framework's own share grew by
  about 30 KB (220 KB compressed). It still exists to stop an addition like
  `MatMenu` (66 KB), which was turned down for breaking it.
- **Two transitive pins are lifted with `overrides`**: Nx 23.2 pins `axios`
  1.18.1 and `follow-redirects` 1.16.0, both with known advisories. The app
  itself uses neither; `axios` was an unused direct dependency since the
  scaffold, and is gone. **npm 10.9.3 crashes** ("reading 'edgesOut'") when
  resolving some peer sets from an old lockfile: drop those packages' lock
  entries and install again, or install once with `npx npm@11`, then let
  npm 10 run `npm install` so `npm ci` (CI, the images) accepts the lock.
  **A third override is scoped, not a pin**: `@swc/cli` → `chokidar ^6`.
  Angular 22.3's compiler hoists chokidar 6, and `@swc/cli` — never
  installed, only an optional peer of `@nx/js` — asks for 5, which npm
  refuses to resolve. **Moving Angular or Nx a minor at a time defeats npm
  10's incremental resolver** (their packages pin each other as peers):
  delete every lock entry of the family, nested ones included, run
  `npm install` twice, and check with `npm ci` before committing.
  **Nx has to support the Angular release**: Angular 22.3's architect added
  an `exports` map, and Nx before 23.3.3 imported a file path it now refuses.
- `prisma generate` runs via postinstall. If types from `@prisma/client` are
  missing, run it manually before debugging anything else.
- The Alpine runtime needs the musl binary target — already set in
  `schema.prisma`, do not remove it.
- Migrations run at container startup, never in a Dockerfile layer.
- **Every route is rate limited**, per route and per caller — the signed-in
  pilot, else the address — by `RateLimitGuard`, a global guard registered
  after `JwtAuthGuard` so the pilot is already known. **Every number is an
  environment variable** (`RATE_LIMIT_*` in `env.schema.ts`, defaults 300
  requests and 60 writes a minute), so a limit that proves too tight is a
  restart, not a release; the production compose file passes each through as
  `${…:-}`, and empty means the default. `rateLimits()` builds them from
  `ConfigService` at start-up. A route that differs — sign-in, new comments,
  the URL preview, upload signing — is marked `@RateLimit('…')`, which only
  names its limit; `ROUTE_LIMITS` beside the guard says which variable sets
  it and which default it replaces. A flight-log upload is _looser_, since a
  LOGS folder signs one file after another. A
  refusal is 429 with a sentence the client shows as it is, and a standard
  `Retry-After`. Counts live in memory: one API process. **A page the client
  server renders forwards the visitor's `X-Forwarded-For`**
  (`serverApiInterceptor`), or every visitor would count as the rendering
  server. The health check is never limited (`rate-limits.e2e.spec.ts`).
- **Who may sign in is changed on the Admin page (`/admin`), not in `.env`.**
  The `settings` module keeps one `app_settings` row — `open_registration`
  and `allowed_emails` — and `auth` asks `SettingsFacade.permitsSignIn` at
  every sign-in, so a change needs no restart. `OPEN_REGISTRATION` and
  `ALLOWED_EMAILS` are only the row's **starting values**, read once when it
  is first created; changing them later does nothing. Closed with an empty
  list means nobody can sign in — the intended default, not a bug. `*` no
  longer opens sign-up; it is dropped from the starting list.
- **An admin is a user whose `role` is `ADMIN`.** The column existed unused
  until the Admin page; its migration made the oldest account the admin, and
  anyone else is promoted by a deliberate `UPDATE users SET role = 'ADMIN'`.
  `GET`/`PATCH /admin/settings` answer 403 to everyone else, and the client
  shows the link and the route only to an admin (`adminGuard`). An admin who
  closes sign-up and takes their own address off the list can no longer sign
  in again — existing sessions keep working, and the row can be fixed in SQL
  (`apps/api/e2e/settings.e2e.spec.ts`).
- **Nobody signs in from a restricted country** — Russia, Belarus, Iran,
  North Korea, Syria and Cuba to start (`BLOCKED_COUNTRIES`, the starting
  value of `app_settings.blocked_countries`, edited on the Admin page). Google
  gives no country, so it is the country of the sign-in's IP, looked up in
  DB-IP's "IP to Country Lite" file (`geo/`, `CountryLookup`) — local, nothing
  sent anywhere; CC BY 4.0, credited on `/about`. The API image downloads it
  at build time (`scripts/download-geoip.mjs`); in development run
  `npm run geo:download`. Without the file nobody is refused, and the log says
  so. Refused at every Google sign-in, new pilot or registered, before any
  account is made; admins never. `users.last_sign_in_country` is kept even
  for a refused attempt, and the Pilots table flags a restricted one. The
  visitor's address is `request.ip` with `TRUST_PROXY_HOPS=1` (Caddy, which
  replaces any X-Forwarded-For a visitor sends). A VPN gets around all of it
  (`restricted-countries.e2e.spec.ts`).
- **A pilot is ACTIVE, RESTRICTED (read-only) or BLOCKED** (`users.status`),
  set from the Admin page's Pilots table (`PATCH /admin/users/:id`; an
  admin's own status never changes there). Blocked is refused at sign-in, at
  refresh and by `JwtStrategy` on every request, so it bites at once rather
  than when the access token runs out. Read-only is one check in the global
  `JwtAuthGuard`: anything but GET/HEAD/OPTIONS answers 403 unless the route
  is `@AllowedWhenReadOnly()` — kept for leaving the app. A refused Google
  sign-in redirects to `/login?denied=1` rather than showing the browser a
  JSON 403 (`apps/api/e2e/admin-users.e2e.spec.ts`). Google's photo
  (`users.avatar_url`) is never shown anywhere — this site never calls Google;
  the Pilots table shows the photo a pilot uploaded.
- **Each pilot has a storage limit**: `app_settings.default_storage_quota_bytes`
  (512 MiB to start, set on the Admin page) unless `users.storage_quota_bytes` gives them
  their own. Usage is photos, post images and flight logs, summed in SQL in
  the users repository (`storageUsedBy`); an upload signed but never finished
  counts for a day, then stops. `media` and `flight-logs` ask
  `UsersFacade.assertCanStore` before signing an upload, and going past
  answers 413 with "Your storage is full: …", which the client shows as it
  is (`core/api/api-error.ts`). Spot covers are not counted — a few KB each,
  made by the server. `GET /users/me/storage` is a pilot's own
  (`apps/api/e2e/storage-limit.e2e.spec.ts`).
- **A pilot deletes their own account** at `/account` (their name in the
  toolbar), typing DELETE to confirm. `DELETE /auth/me` lives in `auth`
  because the session cookie is its to clear, and is
  `@AllowedWhenReadOnly()`. `UsersFacade.deleteAccount` deletes **files
  first, then rows**: every key a pilot's uploads were stored under starts
  with their id — photos, thumbnails, logs, spot covers — so
  `StorageGateway.deletePrefix('<id>/')` finds them all, and a storage
  failure leaves the account intact to try again rather than files nobody
  can reach.
- **Signing out only counts once the server says so.** The refresh cookie
  is out of a script's reach, so `AuthStore.logout()` forgets the pilot only
  when `/auth/logout` answered, and says so otherwise — looking signed out
  while the cookie signs you back in on the next visit was worse. "Sign out
  on all devices" on `/account` is `POST /auth/logout-all`, revoking every
  family the pilot has. After account deletion the server has already ended
  it, so `forget()` clears the client without asking
  (`sign-out-everywhere.e2e.spec.ts`).
- **An access token is good only while its session stands.** It carries
  `sid`, its refresh family, and `JwtStrategy` asks `isSessionLive` on every
  request beside the user lookup — one indexed query — so signing out, on
  one device or all, and reuse detection end access at once rather than when
  the 15 minutes run out. A token without `sid` is refused and the client's
  refresh replaces it. **Anything that mints an access token by hand** (the
  browser journeys' pilot, `dry-run-media.mjs`) must also insert a live
  `refresh_tokens` row and name its family as `sid`
  (`instant-sign-out.e2e.spec.ts`). The row delete cascades to everything owned. The only admin is
  refused with 409 (`apps/api/e2e/delete-account.e2e.spec.ts`). **Any new
  stored file must keep its key under `<owner>/`**, or it survives its
  owner's deletion.
- Google identities key on the `sub` claim, never the email.
- **A sign-in lasts 30 days from the last visit, and 90 at most.** Each
  refresh grants `JWT_REFRESH_TTL` more, capped at `JWT_SESSION_MAX_TTL` from
  the Google sign-in. The start travels in the refresh token's own signed
  `started` claim, rotation to rotation — rotated rows are cleaned up, so the
  table could not say when a session began — and the token, its row and the
  cookie all expire together. Past 90 days the family is revoked and the
  pilot signs in again. A token from before the limit starts its clock at its
  next refresh (`session-lifetime.e2e.spec.ts`).
- **An email Google has not verified is refused**, first thing in
  `signInWithGoogle`: the allowlist matches on the address, and an identity
  not seen before is linked to the account that has it, so an unverified
  one would let anyone walk into someone else's hangar. Read from the raw
  `email_verified` claim; missing counts as unverified. The login page says
  so (`?denied=unverified`) (`verified-email.e2e.spec.ts`).
- **A price's currency is one from a list** — `CURRENCIES` in
  `libs/shared/src/lib/currency.ts`: the hryvnia and the 40 currencies the
  National Bank of Ukraine publishes a rate for, so every price can be
  converted into a total. Part prices, repairs and a bought quad's price all
  go through `optionalCurrencySchema`; the client's fields are
  `sh-autocomplete`s over `CURRENCY_OPTIONS` that start on the pilot's
  `users.home_currency` (`PATCH /users/me/currency`, USD until chosen). A
  currency read off a shop page is taken only if `isCurrency`. Adding one to
  the list means adding a rate source that covers it
  (`currency.e2e.spec.ts`).
- **Exchange rates come from the National Bank of Ukraine**, in their own
  `exchange-rates` module: `exchange_rates` holds hryvnias per unit, one row
  per currency per day, and `conversion.ts` (pure, specced) goes from any
  currency to any other through the hryvnia. Nothing is fetched on a
  schedule: `ExchangeRatesFacade.totals` converts each price at its own day's
  rate, and a day not stored yet is converted with the nearest stored day —
  marked `exact: false` — while a `rates.fetch` job fetches and keeps it. A
  past rate never changes, so each day is fetched once, and no request ever
  waits on the bank. `RateSource` is the seam: `NbuRateSource` in
  production, `StubRateSource` in the e2e suite (`exchange-rates.e2e.spec.ts`).
  The NBU's address and how long to wait for it are config, not code:
  `NBU_RATES_URL` and `NBU_RATES_TIMEOUT_MS` in `env.schema.ts`, read through
  `ConfigService`, with the bank's own address and ten seconds as defaults.
  **The cost rollup leads with converted totals**: `BuildCostDto.converted`
  holds the parts and the repairs each added up in the viewer's home currency
  and USD (`totalCurrencies`) — a fitted part at its purchase source's date,
  a bought quad at its "built on" day, a repair at its own — and the build
  page shows them as "≈ ₴… · ≈ $…" over what was actually paid, per currency
  (`cost-lines.ts`). The viewer's currency rides on `AuthenticatedUser`, read
  afresh on every request (`converted-cost.e2e.spec.ts`).
  **Every single price reads the same way too: what was paid, then ≈ home ·
  ≈ USD.** A part source (`PartSourceDto.converted`), a repair
  (`RepairDto.converted`) and a bought quad's price
  (`BuildCostDto.converted.boughtFor`) each carry their own conversions, made
  by `ExchangeRatesFacade.each` — one rate lookup for a whole list, at each
  price's own day. The mappers leave `converted` empty because they do not
  know the viewer; the services fill it (`SourcePrices` in `parts`, which the
  parts facade also applies when `build-parts` passes `convertInto`). Redaction
  is unchanged: a reader without `shareCosts` gets no sources and no repair
  cost, so no conversions. The client lays every one out with `sh-price`
  (`core/components/price`, over `priceLine` in `core/format/money.ts`), and a
  component row shows its purchase, or "Included" for a part a bought quad
  came with (`row-price.ts`).
- **A link a pilot pastes is a web address and nothing else.** Shop links
  (a part source's `url`, a bought build's `purchaseUrl`) and the preview's
  input go through `webLinkSchema` (`libs/shared/src/lib/web-link.ts`):
  `http(s)` and a real domain, never `javascript:`, `data:`, `file:` or a bare
  IP. Every outside link the client renders — those, and links in a post's
  Markdown — opens in a new tab with `rel="noopener noreferrer nofollow ugc"`
  and names its site (`linkHost`, the `linkHost` pipe); a Markdown link that
  is not a web address stays its words. **The URL preview is the one place
  the server opens an address someone else chose**: it connects through
  `publicOnlyLookup`, which refuses a name unless every address it resolves
  to is public (`public-address.ts`), follows at most three redirects by
  hand re-checking each, and reads at most 512 KB (`links.e2e.spec.ts`).
- **Nobody else ever sees a pilot's full Google name.** `users.display_name`
  is shown to the pilot (account page) and an admin (Pilots table) only.
  Every owner and author name the API hands out — shared builds and spots,
  comments, post authors and the post's structured data — goes through
  `publicName()` (`libs/shared/src/lib/pilot-name.ts`): the `pilot_name` they
  set on `/account` (`PATCH /users/me/name`), else "First L.". A repository
  that selects `displayName` for someone else's eyes must select `pilotName`
  beside it and call `publicName` (`apps/api/e2e/pilot-name.e2e.spec.ts`).
- **A pilot's face is a photo they upload, never Google's.** `/account`
  uploads it through the presigned rails (`POST /users/me/photo/uploads`, then
  `…/:assetId/commit`); commit keeps only a 256 px square WebP with no EXIF
  at `<id>/photo/<uuid>.webp`, deletes the upload and any photo it replaces,
  and points `users.photo_asset_id` at the asset — one row, so it counts
  toward the storage limit, and the display backfill skips it. Its address
  never expires: `pilotPhotoUrl` (`libs/shared`) builds
  `/api/users/:id/photo?v=<asset id>`, a public route redirecting to a fresh
  signature like a post's images, so a repository that already joins `users`
  for a name selects `photoAssetId` beside it and hands out
  `ownerPhotoUrl` / `authorPhotoUrl` without asking `media`. `sh-avatar`
  (`core/components/avatar`) draws it, or the name's first letter, beside
  "Shared by", post authors, comments and the Pilots table
  (`pilot-photo.e2e.spec.ts`).
- **Nx injects every `.env` value into every task**, and the Angular dev server
  honours `PORT`. With `PORT=3000` set for the API, `nx serve client` grabbed
  3000 too and nothing bound 4200 — and on Windows the second bind _succeeds_
  (`::1:3000` alongside the API's `:::3000`), so there is no `EADDRINUSE` and
  no error, just a proxy returning 502. Hence
  `NX_LOAD_DOT_ENV_FILES=false` on the dev scripts. Nothing is lost:
  `@nestjs/config` and the Prisma CLI both read `.env` themselves. Setting
  `port` in the serve target does not help — the env var wins.
- **On Windows, run the tests from PowerShell or cmd, not Git Bash.** Git Bash
  starts child processes in `d:\…` with a lowercase drive letter while
  `node_modules` resolves under `D:\…`, so Vitest loads its runner twice and
  every suite dies with "Cannot read properties of undefined (reading
  'config')" before a single test runs. Nothing is wrong with the tests; CI on
  Linux is unaffected.
- **Git Bash rewrites container paths passed to `docker`.** Anything that
  looks like a Unix path is turned into a Windows one on its way to a
  Windows program: `docker run … server /data` reaches MinIO as
  `server C:/Program Files/Git/data`, an empty folder inside the container.
  It produced a whole afternoon of false results — a MinIO that "formatted"
  the drive and saw no buckets, and a non-root user that "could not start" —
  none of it true. Prefix such commands with `MSYS_NO_PATHCONV=1`, or run
  them from PowerShell. Compose files are unaffected: Docker reads the YAML
  itself.
- **Lint must go through Nx.** ESLint flat config does not cascade, so
  `eslint apps libs` applies only the root config and silently skips every
  Angular and template rule. Use `nx run-many -t lint`, which is what
  `npm run lint` and CI now do.
- **`apps/api/eslint.config.mjs` globs are relative to `apps/api/`**, not the
  workspace root — Nx runs `eslint .` with `cwd: apps/api`, so that is ESLint's
  basePath. A block written as `files: ['apps/api/src/**']` matches nothing.
  This already bit us once: the root config's `apps/api/**/*.ts` block was dead
  for as long as it existed, and went unnoticed only because
  `consistent-type-imports` ignores decorated constructor parameters under
  `emitDecoratorMetadata`. Check with
  `cd apps/api && npx eslint --print-config <file>` before trusting a new
  path-scoped rule.

## Commands

```bash
npm run dev            # api :3000 + client :4200 (public pages server-rendered)
npx nx run client:serve-ssr   # the built client server on :4000
npm run db:up          # postgres + minio
npm run db:migrate     # create/apply a migration
npm run db:studio      # stand-in admin UI
npm run db:seed        # demo inventory, one real part per category
npm run db:seed:undo   # remove it again
npm run lint           # type-aware, zero warnings tolerated
npm run typecheck
npm test               # API unit tests (Vitest) — from PowerShell on Windows
npm run test:e2e       # API end-to-end, needs db:up first
npm run test:browser   # browser journeys against the built images (ports 80/443 free)
npm run coverage       # every suite, then each area against its floor
npm run coverage -- --skip-e2e   # without a database; floors not enforced
npm run build
```

`prisma/seed.ts` is a **script, not a migration**. Migrations run at container
startup on every deploy, so demo data in `prisma/migrations` would land in
production. The seed is additive, idempotent and reversible, and it will not
delete a part whose units are fitted to a build.

Lint uses `strictTypeChecked` + `stylisticTypeChecked`. If a rule fires, fix
the code rather than disabling the rule; the few existing inline disables each
carry a comment explaining why.

**`npm test` is unit tests; `npm run test:e2e` is a separate suite.** The
unit target ends in `src` (`vitest run --root apps/api --environment node
src`) — **without it vitest also picks up `apps/api/e2e`**, which has no
database in CI's `verify` job and failed every push until it was scoped. The
former (`apps/api/src/**/*.spec.ts`) covers pure parsers and planners with no
I/O. The latter (`apps/api/e2e/`) boots the real `AppModule` through
`@nestjs/testing` and drives it with real HTTP requests, against a real
Postgres and MinIO — no mocked repositories, because repositories, services,
the import job and cross-tenant ownership had no coverage at all until this
suite. `scripts/run-e2e-tests.mjs` derives a separate database and bucket
(`<name>_test`, `<bucket>-test`) from `.env` so a run never touches your own
logbook, and CI gives it its own Postgres and MinIO service containers. The
one production seam it swaps is `BlackboxDecoder`, for a stub that reads
already-decoded fixtures, so no test needs the native decoder or Docker. Full
rationale and how a test is put together: `apps/api/e2e/README.md`.

**Browser journeys are the one exception to "client tests are logic,
never UI".** `apps/browser-e2e` drives five things a pilot does — read the
blog and a post, open a build, upload a photo, import a radio log, see the
spots map — in Playwright's Chromium, on a desktop and a phone viewport,
against the images that ship: `scripts/run-browser-tests.mjs` brings up the
`deploy/` stack behind Caddy as its own compose project, runs them, and takes
it down. **Any console error, page error or Content-Security-Policy violation
fails a journey** (`support/fixtures.ts`); the visitor's 401 from
`/api/auth/refresh` is the one expected error, allowed by its address. The
pilot is inserted and signs in through `/auth/callback#access_token=…` with a
token signed by the stack's own secret, as Google's redirect would. Keep them
few and about journeys: no component tests, no screenshot comparisons. CI's
`browser` job runs them on the images it builds, and publishing waits for it.
The first run caught what the manual checks missed: zod 4 probes `new
Function` as schemas are defined, which the policy refuses on every page —
hence `apps/client/src/zod-config.ts`, the build's `polyfills` entry, setting
`jitless` on zod's global before any chunk loads.

## State

**Done:** workspace, docker-compose (Postgres + MinIO), Google OAuth with
rotating refresh tokens and reuse detection, ESLint + Prettier, CI that
verifies and publishes images to GHCR. **Every V1 feature:**

- Builds CRUD end to end, status as colour and icon
- Parts inventory — catalogue (`parts`), physical units (`part_units`), price
  sources (`part_sources`), paste-a-URL OpenGraph enrichment
- Install/remove on a build (`build_parts`) with a cost rollup that sums only
  rows marked as actual purchases
- **A quad bought ready-made** (BNF/PNP/RTF) is a build with `bought_complete`
  and its own `purchase_price` / currency / vendor / url — paid for once, as a
  whole. On such a build an INITIAL install is a part it came with: covered by
  the quad's price, counted as `stockCount`, never as unpriced, and never
  added again even if that part carries a price of its own. Replacements and
  upgrades fitted since add their own purchase. The rollup reads the price
  from `findBuildAccessForViewer`'s join on `builds`; the build DTO nulls the
  price, vendor and link for a reader without `shareCosts`
  (`apps/api/e2e/bought-builds.e2e.spec.ts`). Its spec sheet goes in at once
  through `POST /builds/:id/parts/stock` (the build page's "What it came
  with"): each line becomes a part with `count` units via
  `PartsFacade.createWithUnits`, every unit fitted INITIAL. The parts cannot
  share build-parts' transaction, so the build's owner is checked first and
  the parts are taken back through `PartsFacade.deleteParts` if fitting fails.
- Repairs, with installs linkable to the repair that caused them
- Firmware config snapshots — Betaflight CLI captures parsed by a function
  shared with the client, downloadable under Configurator's own filename
  convention, and loadable back from a saved `.txt`
- Config diff viewer — side by side, virtual-scrolled, caveats stated up front
- Build photos — presigned PUT straight to storage, EXIF stripped and a
  thumbnail made on commit, carousel with a full-size viewer, cover image

**V3, first slice — flight log import (EdgeTX CSV).** Drop the radio's whole
LOGS folder: the client hashes every file, asks which checksums the server
already has, and uploads only the new ones, each straight to storage on a
presigned PUT. `POST /flight-logs/imports` answers 202 and the
`flight-log.import` job parses in the background; the client polls. A file that
is not a readable log fails on its own; anything unexpected fails the attempt
so the job retries, and a retry skips what was already parsed.

- `edgetx-csv.parser.ts` is pure and tested. Columns are matched by name
  without their unit, so every sensor is optional except the clock. A pause of
  more than 30 s splits a file into flights; when Betaflight's flight mode is
  logged, only armed rows count (`ACRO*` means disarmed), so bench time is not
  flight time.
- **A quad that sends no telemetry still gives a useful flight.** The receiver
  logs its own link statistics (RQly, 1RSS/2RSS, RSNR, TQly, TPWR) and the
  radio logs its sticks, channels and battery, so those need nothing from the
  flight controller. Without a flight mode, the arm switch on CH5 times the
  flight — ExpressLRS requires arming on AUX1 — but only if it moved during
  the log. Three things the first real log (an Air65 with telemetry off)
  turned up: EdgeTX **quotes text cells** (`""`, `"ACRO*"`), which hid the
  disarmed star; current and capacity **read 0, not blank**, when nothing
  sends them, so a flight-long zero is stored as null; and the date was
  **2000-01-01** — a radio whose clock is unset. The flights page flags any
  session before 2015 as "radio clock not set".
- **EdgeTX writes its header once, but a row's columns change** when a sensor
  comes online or its link goes stale mid-log — the flight controller's
  telemetry arriving a few seconds late inserts columns into every later row,
  and the header is never rewritten. A fixed header index then reads the wrong
  cell (current came through as link quality: "LQ −1006%"). Link stats, sticks
  and channels are read counting back from each row's own end; the columns
  before them are trusted only on a row whose layout still matches the header.
- **Times are the radio's wall clock stored as UTC** — the radio records no
  zone. Render them with `timeZone: 'UTC'` or every flight shifts.
- Sessions group flights less than 90 minutes apart and keep their ids across
  re-imports: `session-planner.ts` (pure, tested) reuses a group's existing
  session, merges ones a new flight bridges, and splits one a deletion gaps.
- Without a chosen build, a flight goes to the build named like the radio
  model, case-insensitively — most radios name the model after the quad.
- **A flight's battery pack is set by hand** — a log never says which pack was
  plugged in. It is a unit of a `BATTERY` part (`flights.battery_unit_id`, SET
  NULL), set on one flight or on many at once through `PATCH /flights`, which
  changes every named flight or none of them. **A battery part's page is the
  pack registry**: each unit, by the label written on the pack, with its
  cycles, airtime, average sag, lowest voltage, the charge an average flight
  drew, and how its sag is trending — the average of its last third of flights
  against its first third, shown from six flights on and coloured once a fifth
  worse than it started (`pack-summary.ts`). Picking a pack filters the charts
  below it. A cycle is a flight — counted from the flights, never stored, as
  `fitted` is for units — and retiring a pack is its unit's condition, so
  none of this needed a `batteries` table of its own.
- **A log counts as imported while a flight from it is still in the
  logbook** (or if it never held one). Delete every flight a log gave and the
  next drop imports it again; delete only some and the rest keep it imported,
  so a flight deleted as "not really a flight" stays deleted. The first cut
  keyed this on `status = PARSED` alone, and a log whose flights had all been
  deleted could never be brought back.
- Real SD-card logs go in `apps/api/src/flight-logs/formats/edgetx/__fixtures__/`;
  the spec parses every one. `npm test` runs the API suite.

**Betaflight blackbox logs** come in on the same pipeline, and carry what a
quad with telemetry off never sends the radio: pack voltage and current.

- **Decoded by Betaflight's own `blackbox_decode`** (GPL-3.0, run as a separate
  program, never linked). The API image builds it from source at a pinned
  commit; where it is not installed, `BLACKBOX_DECODE_DOCKER_IMAGE` runs it
  through Docker — build that image with `npm run decoder:build`, since Windows
  has no C compiler. The npm `blackbox-log` parser refuses Betaflight 4.5 logs
  outright. `blackbox-csv.parser.ts` is pure and tested on decoded CSV from
  real logs (`flight-logs/formats/blackbox/__fixtures__/`).
- **One `.bbl` is one power-on, with a log per arm.** Logs less than 30 s apart
  join into one flight, as EdgeTX rows do, so a crash and a re-arm do not split
  a pack's flying. Charge is counted from current over time: the decoder's
  `energyCumulative` carried on across logs and read double within one.
- **A blackbox records no date.** A flight controller's clock is almost never
  set (`0000-01-01`), so the import asks which day the logs were flown. Files
  land on that day in `btfl_NNN` order, ten minutes apart, stored with
  `time_recorded = false`: those times only order the day, and the logbook
  says "time not recorded" instead of showing them.
- A flight controller's USB drive also offers `btfl_all.bbl`, the whole flash
  repeating every log, and a `padding.txt` of zeros. Both are skipped.
- Builds match a craft name or radio model ignoring case and spaces, so the
  flight controller's "Cinelog 20" finds the build Cinelog20.

**A flight's path is read back out of its log, never stored again.**
`GET /flight-logs/tracks/:flightId` finds the file the flight's fixes are in —
the GPX that joined it, or the radio log it was read from — fetches it from
storage, parses it again, cuts it to the flight's own window with a few
seconds of slack either side, and thins it to at most 600 points. The route
lives in `flight-logs` because the file is that module's to parse, and the
flight is reached by a join on `flights` inside its repository, as
`findImportedChecksums` already does. A blackbox flight has a path only where
a GPX joined it: its own log records no time of day to place fixes against.
The map (`sh-flight-map`) opens under a flight's row in the logbook and
scrubs through the track.

**And so is what the quad was doing.** `GET /flight-logs/timelines/:flightId`
is the same journey for the figures rather than the positions: the flight's
own log — never a GPX that joined it, which records where the quad was and
nothing else — parsed again into `LogSample`s, cut to the flight's window and
thinned to at most 400 points. What a log holds decides what is drawn: a
radio heard the link, the sticks and its own battery; a flight controller
watched the pack a thousand times a second and knows nothing of the link. A
blackbox flight is placed by rebuilding `blackboxOrigin` from the day the
import stored the flight on, which is the only clock its frames have.
`sh-flight-timeline` draws one row per figure — volts, amps and percentages
share no axis, and two y-scales on one chart is the mistake that makes a
chart lie — with a crosshair that reads every row at the same moment.
The arithmetic is in `timeline-series.ts` and the scales both it and the
trend charts use are in `flights/chart-scale.ts`, because a spec may not
import a component.

**The trend charts are three, not four.** Pack sag and worst link quality per
flight earn their place — the second is a failsafe risk nobody feels while
flying — and cumulative airtime is a running total worth seeing. Average
throttle against peak current was dropped: it was a scatter plot of two
numbers that say almost nothing about a flight. The trends answer "how is
this quad, this pack, this season going?"; one flight's own timeline answers
"what happened on this flight?". Betaflight's own Blackbox Explorer remains
the microscope for a log at kHz rates, PID traces and all — what this app
adds is that every flight, from any log format, tells its story in the same
row of the same logbook.

**Import and the logbook are two modules.** `flight-logs` owns uploads, the
import job and the log formats; `flights` owns flights and sessions, and
`flight-logs` reaches it only through `FlightsFacade` — sessions regroup on
every flight write, and only `flights` knows how. They were one module until
the second format arrived, with the import job injecting the flights
repository and branching on format.

- **Each format is a `LogReader`** under `flight-logs/formats/<format>/`: its
  content type, its storage extension, and how its bytes become flights, with
  the pure parser and its fixtures beside it. `LogReaders` holds them as a
  `Record<LogFormat, LogReader>`, so a format added to the shared enum without
  a reader fails to compile, and neither the upload nor the job branches on
  format.
- The parsers import `FlightFigures` from `flights` as a type only, which the
  compiler erases. Keep them that way: **Vitest cannot resolve
  `@spothub/shared`**, so a pure file under test must not import it — which is
  why `SESSION_GAP_MS` sits in `flights.constants.ts`, not in
  `session-planner.ts`.
- The client splits the same way. `FlightLogsStore` never reloads the
  logbook; `flights.page` composes both stores and reloads `FlightsStore` once
  an import is over.

**GPX tracks** from a phone, goggles or GPS logger complete the formats. A GPX
file has positions, heights and true UTC times, and nothing else, so it adds
a track to a flight rather than being one.

- **A track joins the radio-log flight it lines up with.** `track-matcher.ts`
  (pure, tested) tries the track's times as recorded, then shifted by whole
  quarter hours, nearest first: a radio's clock is usually local time, and
  every real zone offset is a quarter-hour multiple. A flight is chosen only
  when exactly one flight's take-off and landing are both within 30 s at the
  first shift where any is; blackbox flights never match, their times being
  invented. A flight that already has GPS from its radio log keeps it; one
  without takes the track's figures. A track that lines up with nothing is
  stored as a GPS-only flight.
- **A joined track is linked, not stored.** `flights.track_log_file_id` (SET
  NULL) points at the GPX file, and "still imported" counts those links as it
  counts flights — without that, a GPX that only joined a flight would look
  new on every folder drop.
- GPX has no speed, so speed is measured from positions over windows of at
  least a second. `formats/gps-track.ts` sums distance, height, speed and
  home distance for both GPX and EdgeTX, which passes its GPS module's own
  speed readings instead.
- **EdgeTX logs speed in the unit its sensor sends** — `GSpd(km/h)` from
  ExpressLRS, `GSpd(kts)` from FrSky — and the parser converts from the unit
  in the heading. It once read knots as km/h and halved every top speed.
- The GPS fixtures are synthetic (a supplied EdgeTX log with GPS, and a GPX
  generated from it two hours earlier, as UTC); see their `README.md`s.

The API was restructured into one module per bounded context — `builds` used to
hold four, and `parts` held its catalogue, units, sources and URL preview in one
controller and one 301-line repository. Cross-module access now goes through
facades, enforced by lint. One route moved with it: linking an install to a
repair was `PATCH /builds/:buildId/repairs/installs/:installId` and is now
`PATCH /builds/:buildId/parts/:installId`, because the `repairId` column belongs
to the install. `RepairsFacade.existsForBuild` also closed a hole on the install
path, which accepted a `repairId` from another build without checking it.

Eight migrations applied. Two are hand-written because Prisma cannot express
them: `part_status_condition_only` (a `CASE` conversion between enum types) and
`part_units` (a `generate_series` expansion where only _open_ installs get a
distinct unit). Read those before changing the parts model.

CI builds both images on every run — pull requests included — and pushes to
GHCR on a branch, tagged with the branch name, the commit sha, and `latest` on
the default branch. Building them for the first time turned up three faults
worth remembering:

- There was no `.dockerignore`, so `COPY . .` dropped the host's `node_modules`
  over the one `npm ci` had just installed inside the image.
- The runtime stage installs with `--ignore-scripts`, which leaves
  `@prisma/engines` empty, so `prisma migrate deploy` tried to download the
  schema engine on boot — needing network at container start and write access
  the unprivileged `app` user does not have. The engines are copied from the
  build stage instead, where `prisma generate` has already fetched them.
- CI ran on pull requests but never on a push to `dev`, and a pull-request run
  deliberately builds without publishing — so no image would ever have been
  pushed for the branch the work actually lands on.

The GHCR packages are **private** by default, so the first deploy needs a pull
secret unless they are made public.

**`deploy/` is the production stack**: `docker-compose.yml`, a `Caddyfile` and
an `.env.example`, with the runbook in `deploy/README.md`. Nothing builds on
the server — the compose file runs the GHCR images by tag, so a deploy is a
pull and a restart and a rollback is pinning `SPOTHUB_TAG` to a `sha-` tag,
which is immutable where a branch tag is not.

**`dev` is where work lands; `master` is what production runs**, and a release
is a merge from `dev` into `master`. CI builds both, so each has a moving
image tag of its own; the server pulls `master` and never `dev`, which moves
with every ticket. Caddy terminates TLS for the site and
for storage, and is the only container that publishes a port. Three things
about it are not obvious:

- **Every page carries a Content-Security-Policy with a fresh nonce**, sent
  by `server.ts` rather than Caddy because a nonce cannot be a fixed line.
  `index.html` puts a placeholder in `ngCspNonce`; the build copies it onto
  every inline `<script>`/`<style>` and server rendering onto the ones it
  adds (event replay, the critical-CSS loader), and `withNonce`
  (`content-security.ts`) swaps it per response — only inside `nonce`
  attributes, never in a post's text. Scripts are strict; styles allow
  inline. A new outside source (a tile server, an embed) must be added
  there, and **`STORAGE_ORIGIN`** must reach the client container or photos
  and uploads are refused. Production only; `CSP_MODE=report` turns it into
  Report-Only without a release. Caddy sends the static headers (HSTS at a
  day, COOP, Permissions-Policy); the API's own comes from helmet.
- **The client is refused on its own domain unless `NG_ALLOWED_HOSTS` reaches
  it.** `AngularNodeAppEngine` resolves the setting as `options?.allowedHosts
?? getAllowedHostsFromEnv()`, so passing a list in `server.ts` — as it did —
  makes the environment variable dead and every request answers 400.
  `server.ts` reads the variable itself now and falls back to `localhost`.
- **`NG_TRUST_PROXY_HEADERS=x-forwarded-proto,x-forwarded-host` is not
  optional.** Untrusted, `SITE_ORIGIN` is built from the address Caddy
  forwards to, so every canonical link, `og:url` and sitemap entry would name
  `http://client:4000`.
- **Storage has two addresses, and they are not interchangeable.**
  `S3_ENDPOINT` is where the API itself reads and writes (`http://minio:9000`,
  inside the network); `S3_PUBLIC_ENDPOINT` is what presigned URLs are signed
  against, because those are handed to a browser, which cannot resolve a
  container. SigV4 signs the host, so one client cannot serve both and
  rewriting the host afterwards would invalidate the signature —
  `S3StorageGateway` keeps a second `S3Client` purely for signing. Unset, they
  are the same, which is the development case. The first dry run found this
  the hard way: the API signed for the public name and then could not resolve
  it itself, and every photo commit died on `getaddrinfo ENOTFOUND`.

**MinIO comes from Chainguard, pinned by digest.** Its own images are gone:
withdrawn from Docker Hub in 2025, then from quay in November 2026, with the
`minio/minio` repository archived — every pull failed, CI's e2e job died at
"Start MinIO", and the release to `master` was blocked. Bitnami's image went
the same way earlier. `cgr.dev/chainguard/minio` is still built from source
and current; CI and both compose files pin the **same digest**, because a tag
can be withdrawn or moved, which is how both earlier images broke. To move to
a newer build, pull `:latest`, read its digest, and change all three places
together.

- **CI and production run it as Chainguard's default non-root user**; their
  drives start empty. **Development runs it as root**, because a volume made
  before the switch was written by MinIO's own image, which ran as root, and
  the non-root user refuses to start on it. This build reads that old data in
  place — no migration.
- **`createbuckets` uses the MinIO image itself**, which carries a shell and
  `mc`. Chainguard's own `minio-client` image has no shell to run the two
  commands in.

**The stack is testable without a server.** `deploy/TESTING.md` brings the
published images up on a laptop behind Caddy's own certificate and walks every
check, and `scripts/dry-run-media.mjs` proves the one path no `curl` of a
public page reaches: a presigned upload straight to storage, and the commit
that reads it back and makes a thumbnail. Run it before trusting a change to
the deployment — both faults found so far surfaced on the first real run and
neither was visible in the files.

**Spots** are places to fly, kept apart from flights on purpose: a spot is
something you plan around and describe, not something a log proves. A spot has
its own page and a Leaflet map (`/spots`), where clicking an empty place offers
"Add a spot here", and the form's pin and its coordinate fields move each other.

- **Coordinates are `Decimal(9, 6)`** — about 11 cm — and the contract rounds
  to six places, so what the form shows is what is stored. The repository hands
  them out as numbers.
- **Leaflet is touched in two presenters, `spot-map` and `flight-map`.** They
  are not one component: a map of pins someone picks a point on is not a single
  line played back, and what they share — the tile source, the glyph markers,
  the resize — is small enough to copy rather than wrap in a map framework.
  Pins are `divIcon`s
  holding a Material Icons glyph: Leaflet's default marker images are URLs a
  bundler rewrites into paths that do not exist. **`leaflet.css` is `@use`d
  from `styles.scss`.** Without it the panes lose their absolute positioning,
  and tiles land scattered with dark gaps and no zoom buttons. It is not in
  `project.json`'s styles list, because a running dev server reads that list
  only at start-up and kept serving maps without it; from the map component it
  blew the 8 kB per-component style budget. `invalidateSize` runs a frame
  after the ResizeObserver fires; calling it inside the callback is a layout
  loop.
- **"Add location" is the at-the-field action.** One tap asks the browser's
  Geolocation API for a fresh fix (`DeviceLocation`, the one place `navigator`
  is asked), `POST /spots/drafts` saves it as a private draft named "Unnamed
  location", and the edit form opens on it. Saving that form sends
  `isDraft: false`, which is also the one time a slug is rewritten — the
  placeholder's `unnamed-location-3` was never an address worth keeping. The
  contract accepts only `false` there: a spot never goes back to being a
  draft. **Anything that lists spots publicly must filter out drafts.**
  Geolocation needs a secure context — HTTPS, or localhost in development.
- **A spot's visibility is who can open it.** Private is the owner alone;
  Unlisted is anyone signed in who has the link; Public is also listed at
  `GET /spots/shared` (other owners' spots only). A draft is never shared,
  whatever its visibility says. Reads of someone else's spot go through
  `findVisibleForViewer` / `findSharedForViewer`, which name the rule they
  apply; every write stays owner-scoped through `updateMany` / `deleteMany`,
  so sharing opened reading and nothing else. The DTO carries
  `ownedByViewer` — the same spot answers differently to its owner — and the
  owner's display name, joined inside the spots repository, never their
  email. The client keeps the two lists apart in `SpotsStore` and hides
  Edit and Delete wherever `ownedByViewer` is false; `?scope=shared` on
  `/spots` is the shared list.
- **Comments are their own module, `comments`, reaching spots through
  `SpotsFacade.ownerIfVisible` and builds through `BuildsFacade.ownerIfVisible`.**
  One `comments` table serves both: each row has a `spot_id` or a `build_id`
  — exactly one, by a CHECK constraint Prisma cannot express, so it lives in
  the migration — and cascades with its subject. `comment_reads` is shaped
  the same way. The routes are the same six under `spots/:id/comments` and
  `builds/:id/comments`, plus `GET /comments/unread`, which counts spots and
  builds apart for the Spots and Hangar badges. Anyone who can open a spot can ask
  a question, and anyone who can open it can reply; replies go one level
  deep. The question's asker or the spot's owner marks at most one reply per
  question as the answer — never a reply the asker wrote, since a follow-up
  or a thank-you cannot answer their own question (`canMarkAnswer`). Authors reword their own words; a
  comment's author or the spot's owner deletes it. The owner's delete takes a
  question's replies with it (FK cascade); an asker deleting their own
  question that others replied to only clears it — empty body, `deleted_at`
  set, shown as "Question deleted" with no author — so the replies stay. That
  placeholder takes no replies or edits, stops counting as unread, and goes
  for good with its last reply or when the owner deletes it. Those rules are not checks before a write —
  they are the writes' own `where` clauses (`updateBodyForAuthor`,
  `deleteForViewer`'s `OR [author, spot.owner]`, `setAnswerForAskerOrOwner`), so
  a stranger's edit cannot be expressed. A spot someone cannot open answers
  404 for its comments too, never 403. Every change returns the whole
  conversation, with per-viewer flags (`byViewer`, `canDelete`,
  `viewerOwnsSubject`) the client renders rather than re-derives. Unread is
  per owner: `comment_reads` records when the owner last opened a spot or a
  build, and one grouped query counts others' comments since, for the Spots
  and Hangar badges and each card's "N new". The client's
  `sh-comments-section` container carries the whole section, so the spot and
  build pages each drop it in rather than holding the handlers themselves.
- **Every spot map carries its own controls**, in one column: full screen,
  zoom, show my location. They are view state, so they live in `spot-map`
  rather than in each container. Full screen uses the Fullscreen API on the
  map's host and falls back to the host covering the page (`map-covers-page`,
  Escape to leave) where the API is missing, as on iPhone Safari. "Show my
  location" takes one fresh fix through `DeviceLocation`, draws the blue dot
  and its accuracy circle, and forgets it — nothing is saved or handed up. The
  buttons sit in a Leaflet bar that stops click propagation, so pressing one
  never also picks a point.
- **Navigating to a spot is a plain link** to
  `google.com/maps/dir/?api=1&destination=lat,lng` (`googleDirectionsUrl`),
  which opens directions from the phone's position in the Maps app. No API
  key, and nothing is sent until someone taps it.
- **A spot's flight video is a YouTube link, not an upload** — no storage and
  no transcoding. `libs/shared/src/lib/youtube.ts` parses any YouTube link
  (watch, youtu.be, shorts, live, embed, with `t=` or `start=`) into an
  11-character id and a start time, and those two columns are all that is
  stored: never the pasted URL, and one video per spot by construction. The
  spot page loads nothing from Google until play is pressed, then embeds the
  youtube-nocookie player; `bypassSecurityTrustResourceUrl` is only ever given
  a URL built from an id re-checked against YouTube's alphabet. Uploaded,
  transcoded clips are a possible later extension.
- **A build's videos are YouTube links too**, in their own `build-videos`
  module (`build_videos`, up to `MAX_BUILD_VIDEOS` = 20 a build). The form
  says "YouTube links only" before anything is typed and checks a pasted link
  with `createBuildVideoSchema` as it is pasted; the API applies the same
  schema, and a CHECK on `youtube_id` holds the column to YouTube's alphabet,
  so no row can point anywhere else. Whoever may open the build sees them —
  the join on `builds` as in repairs and photos, 404 for a build they cannot
  open — and only its owner adds or removes (`build-videos.e2e.spec.ts`).
- **A spot's cover is its video's thumbnail, stored, not linked.** Pointing a
  card at `i.ytimg.com` would tell Google who browsed which spots. Instead,
  setting a video queues `spot.cover`: the job asks the `YouTubeThumbnails`
  port for the largest thumbnail (`maxresdefault`, else `hqdefault`), crops it
  to a 640×360 WebP with sharp, puts it at
  `<owner>/spots/<spot>/cover-<videoId>.webp`, and records the key only while
  the spot still has that video (`setCoverForOwner` is scoped by it), deleting
  what it made otherwise. A new video, no video, or a deleted spot deletes the
  old image by its exact key; the same video with a new start time keeps it.
  The DTO carries a presigned `coverUrl`, never the key. The e2e suite swaps
  the port for `StubYouTubeThumbnails`, which generates a 4:3 image so the
  crop is tested too. **The port and the crop are infrastructure**, in
  `youtube/` (`VideoCovers.make`): they began in `spots` and moved out when
  build videos needed covers too, as `StorageGateway` left `media`.
- **A build video's cover is made the same way.** Adding one queues
  `build-video.cover`, which stores it at
  `<owner>/builds/<build>/video-<video id>.webp` and records the key only
  while the row still exists and has none. Removing the video deletes it by
  key; deleting the build clears `<owner>/builds/<build>/`, a folder only
  covers live in (photos sit at `<owner>/<uuid>`). At start-up every video
  without a cover is queued, which is how ones added before covers got
  theirs. `BuildVideoDto.coverUrl` is presigned; the build page renews it
  with its photos (`build-video-covers.e2e.spec.ts`). A spec whose requests
  queue jobs waits for them before closing (`e2e/support/jobs.ts`): a job
  still running at shutdown outlives the database connection.
- Tiles come from OpenStreetMap, and nothing else sends a spot's coordinates
  anywhere. Weather was deliberately deferred for that reason.
- **A pilot reports a post or a comment** (`reports`, `POST /reports`): a
  reason — spam, abuse, illegal, something else, which needs words — and up
  to 500 characters. Only what the reporter can open, asked of `PostsFacade`
  and `CommentsFacade` and 404 otherwise, and never their own words (400).
  One row per reporter per post or comment, by unique index; reporting again
  replaces the reason and reopens it. The Admin page's Reports section
  (`GET /admin/reports`, open ones, newest first) shows what was reported
  with its place joined in the reports repository, public names only; Dismiss
  (`PATCH /admin/reports/:id`) closes every open report about the same thing.
  A report goes with its post, comment or reporter (`reports.e2e.spec.ts`).
- **An admin hides or deletes any post or comment**, and hides every post a
  pilot wrote at once (the Pilots table's "Hide their posts"). Hidden is
  `hidden_at` on `posts` and `comments`, not a deletion: a hidden post joins
  drafts in the rule for who may open it — `hiddenAt: null` sits in every
  `SHARED` predicate (posts, likes, post images), so it answers 404 to all but
  its author, who sees it marked, and choosing a visibility does not bring it
  back. A hidden comment leaves the conversation for everyone, admins
  included, except a question with replies, which stays as "Hidden by an
  admin" like a deleted one; it is not counted, reworded, replied to or
  reported. The admin routes live in the module that owns the rows —
  `admin/posts/:id`, `admin/users/:id/posts`, `admin/comments/:id`, each with
  `assertAdmin` — and are the only writes not scoped by owner; every owner
  route is untouched. The Admin page's Hidden section shows them again or
  deletes them (`moderation.e2e.spec.ts`).
- **A pilot blocks another** (`blocks`, `pilot_blocks`: one row per pair,
  never oneself by a CHECK, going with either pilot). The blocked pilot can no
  longer comment or reply on anything the blocker owns — spots, builds, posts
  — and meets 403 "Comments are closed here", never the word "blocked". The
  blocker no longer sees their comments anywhere: they leave the conversation
  like a hidden one, a question with others' replies staying as "From a pilot
  you blocked", and they are not counted as unread. Everyone else sees exactly
  what they saw. `comments` asks `BlocksFacade` both things; `blocks` depends
  on no feature module. A comment carries `authorId` for a signed-in reader so
  Block can name its author (null for a visitor and on a placeholder). Nobody
  blocks an admin. `PUT`/`DELETE /users/blocks/:userId` stay open to a
  read-only pilot; the list (`GET /users/me/blocks`, public names) is on
  `/account` with Unblock (`blocks.e2e.spec.ts`).
- **zod 4 applies `.default()` inside `.partial()`.** An update schema built as
  `fields.partial()` over fields with defaults resets every field a PATCH does
  not name. It was live in builds, parts, part units, part sources and repairs
  from the start: renaming a build reset its status to PLANNING, a note on a
  part wiped its spec, relabelling a unit marked it serviceable again. **Every
  `*Fields` object in `libs/shared` carries no defaults; the create schema
  adds them with `.extend()`.** `apps/api/e2e/partial-updates.e2e.spec.ts`
  holds each entity to it — add a case there for any new update schema.

**Shared builds** follow the spots rule for who can open one — Private is the
owner alone, Unlisted anyone signed in with the link, Public also listed at
`GET /builds/shared` — but a build page reads from four modules, so the rule
is applied in each. `media` sits beneath `builds` (a card's cover), so no
builds facade can be asked; instead `build-parts`, `repairs` and `media` each
ask their own repository `findBuildOwnerVisibleToViewer` /
`findSubjectOwnerVisibleToViewer` — a join on `builds` — and then run their
existing owner-scoped read against that owner. What a shared reader never
gets: other units of a part, when a unit was acquired, a photo's original
file name, firmware captures, flights and packs — those describe the owner's
shelf and logbook rather than this build.

**What it cost and what the owner wrote are the owner's to give**, through two
switches on the build itself, both off by default so nothing was opened by
adding them: `share_costs` (purchase prices, part sources, the cost rollup,
repair cost and currency) and `share_notes` (part and unit notes). The reads
that redact — `withoutOwnersDetails` in build-parts, the repair mapper, and
the rollup route, which answers 404 rather than zeroes to someone who may not
have it — take them from `findBuildAccessForViewer`, the same join on
`builds` that already said who may read at all, so the rule travels in the
query with the rows it guards. Every write stays owner-scoped and untouched.
The client hides every owner section and control where `ownedByViewer` is
false, and does not even request configs, the inventory or the logbook;
`?scope=shared` on `/hangar` is the shared list. **Sharing decides which
signed-in pilots may open a build, never whether a signed-out visitor may** —
every build read is guarded, whatever its visibility says.

**The blog is the public face of the site, and nothing else is** — apart
from `/about`, a static page saying what the site is, what each part does
and how to start — it deliberately lists no privacy or tracking details, and
carries only the DB-IP credit its licence requires — linked from the
visitor's header and a footer on every page and listed in the sitemap. The
blog is the home page (`/`, with `/blog` redirecting there so the feed has one
address) and it renders on the server. The hangar, parts, flights and spots are behind
sign-in, and so are builds: a hangar is personal kit, and a gear list is not
what anybody searches for. Builds were public for one release; the reasoning
and what it cost to undo it are worth remembering before opening anything else.

- **A read a visitor may make is `@Public()` and takes `@CurrentViewer()`**
  — the signed-in user, or null. On a public route the global guard still
  checks a bearer token when one is sent, so an author is recognised there
  too; a missing or bad token just leaves the request a visitor. The public
  reads are the published posts, one post, its images, its comments and its
  likes — and nothing else. Every other read is guarded, so a visitor gets
  401 rather than a redacted answer
  (`apps/api/e2e/private-builds.e2e.spec.ts`).
- **A post a visitor reads simply leaves its builds out.** The builds
  repository answers a null viewer with nothing, so `BuildsFacade.visibleToViewer`
  comes back empty and the post's tags and build cards disappear for a
  visitor while a signed-in reader still sees them. That is deliberate: a tag
  linking to a sign-in wall is worse than no tag. Old `/builds/:id` links
  redirect into `/hangar/:id`, which lands on the build once its reader signs in.
- **Posts are their own module**, `posts`: Markdown by any signed-in pilot,
  with the build visibility rule (Private is a draft, Unlisted opens by link,
  Public is also listed) and `published_at` stamped the first time a post
  leaves Private, then kept. `post_builds` links a post to builds; linking
  asks `BuildsFacade.idsOwnedBy`, so only the author's own builds, and
  reading asks `BuildsFacade.visibleToViewer`, so a build its owner makes
  private drops out of the post for everyone else. The raw link list goes to
  the author only. A summary carries those visible builds as tags (asked for
  once for the whole list), its cover thumbnail and a reading time, which is
  what the blog feed's full-width `sh-post-card` rows show.
- **Likes are one heart per pilot**, on posts and builds, in their own
  dependency-free `likes` module. One `likes` table holds both: a `post_id` or
  a `build_id`, exactly one by a CHECK constraint in the migration, unique per
  user and subject, cascading with either. Anyone who can open the subject
  sees the count (a post's `GET …/likes` is public, a build's is guarded with
  the build); liking is `PUT` and taking it back
  is `DELETE`, both idempotent and both answering the new count. Whether a
  subject may be liked is a join on `posts` / `builds` inside the likes
  repository — a draft or a private build answers 404. Builds and posts carry
  `likes` (`count`, `likedByViewer`) on every DTO, batched for a whole list
  through `LikesFacade`. The client's `sh-like-button` starts from that count
  (so the server's HTML and the browser agree), updates at once and settles on
  the API's answer, and sends a visitor to sign in
  (`apps/api/e2e/likes.e2e.spec.ts`).
- **A post carries a discussion, which is the same `comments` module.** `POST`
  joins `SPOT` and `BUILD` as a comment subject: a third nullable column on
  `comments` and `comment_reads`, with the CHECK widened to
  `num_nonnulls(spot_id, build_id, post_id) = 1`, and the same routes under
  `posts/:postId/comments`. `comments` asks the new `PostsFacade.authorIfVisible`
  who may open a post and who wrote it, so a draft answers 404 to everyone but
  its author. What differs is only the words and one rule: a post has
  "Comments", not "Questions", its author may join in rather than only answer,
  and no reply is marked as the answer — `canMarkAnswer` is false throughout
  and there is no answer route. A summary carries `commentCount`, counted as a
  join inside the posts repository rather than through a facade, which the feed
  rows show beside the likes (`apps/api/e2e/post-comments.e2e.spec.ts`).
- **Markdown is rendered by `sh-markdown`** (`marked`): raw HTML in the
  source is escaped, an image at any outside address becomes a link (loading
  it would tell its host who read the page), and the result still goes
  through Angular's `[innerHTML]` sanitizer. **A paragraph that is only a
  YouTube link plays in place**: `markdownBlocks` (`markdown-render.ts`, pure
  and specced, apart from the component so a spec never loads Material)
  splits the lexed body into runs of HTML and video blocks, and the template
  drops `sh-youtube-player` between them — the same click-to-play player a
  spot uses, moved to `core/components/` for it, so nothing is fetched from
  Google until play. A video link in a sentence, a list or code stays a link,
  and a link's own words become the caption. Video files are never uploaded:
  they would fill the server and need transcoding.
- **A post's images are uploads, not addresses.** They go through the same
  presigned pipeline as build photos — `media` has a `post` subject beside
  `build`, with routes under `posts/:postId/images` — and the body refers to
  one as `![caption](image:<asset id>)`, which `sh-markdown` resolves against
  the post's `images`. `posts.cover_asset_id` is the cover. Saving a body
  deletes the images it no longer shows (the cover excepted) and deleting a
  post deletes them all, through `MediaFacade`, so storage never keeps an
  image nobody can reach (`apps/api/e2e/post-images.e2e.spec.ts`).
- **The editor is our own toolbar over a textarea**, not an editor library:
  images needed our pipeline either way, and posts stay Markdown.
  `core/components/markdown-editor` holds the text transforms
  (`markdown-edits.ts`, no DOM) and `sh-markdown-toolbar`, which writes
  through `execCommand('insertText')` so Ctrl+Z undoes a button. An image is
  a placeholder line until it uploads; the first image on a never-saved post
  saves it as a draft and swaps the address to its edit page with
  `Location.replaceState`, so nothing typed is lost. The toolbar is `sticky`,
  so nothing around it may clip overflow; and the body textarea has no padding
  of its own, because `cdkTextareaAutosize` sizes it to its content and
  padding inside that height scrolls. A loaded post calls
  `resizeToFitContent` itself — the autosize only measures on input. Tables
  are GFM; `sh-markdown` wraps each in a sideways-scrolling
  `.sh-markdown-table`.
- **Only the home page, `blog/:id` and `about` render on the server**
  (`app.routes.server.ts`); everything behind sign-in stays browser-rendered,
  since the server holds no session and the map touches browser APIs as it
  loads. `apps/client` builds
  to a Node server (`src/server.ts`) instead of static files, and its image
  runs that rather than nginx. It needs `API_INTERNAL_ORIGIN` (how it reaches
  the API without leaving the network) and `NG_ALLOWED_HOSTS` (the site's
  domain — Angular answers any other Host header with 400).
- **The blog is written to be found.** Every public page sets its own title,
  description, canonical address and Open Graph and Twitter tags
  (`core/seo/page-meta.ts`), and a schema.org block beside them
  (`core/seo/structured-data.ts`): `Blog` on the feed, `BlogPosting` on a
  post with its author, dates and word count. A page with no picture of its
  own shares `public/share.jpg` (`DEFAULT_SHARE_IMAGE`, 1200×630), so no link
  to the site goes out as bare text. `SITE_ORIGIN` is the request's
  own origin on the server and `location.origin` in the browser, so no domain
  is configured anywhere. The Node server itself serves `/robots.txt` — every
  signed-in path disallowed, since a crawler would only meet the login page —
  and `/sitemap.xml`, built from `GET /posts/published` and cached for five
  minutes.
- **A post's images have addresses that do not expire.** `postImageUrl`
  (`libs/shared`) builds `/api/posts/<post>/images/<asset>/file` — and
  `/thumb` — which a public route answers with a redirect to a freshly
  presigned URL, cacheable for five minutes. The bucket stays private and
  every request asks again whether the post may be read, so a draft's images
  are still nobody else's. That address is what a post's DTO carries, which
  is what makes `og:image` and a picture card possible at all, and it also
  fixes a page left open losing its images when the signature expired. Build
  photos stay presigned: they are not public reading. **A draft's images are
  presigned too**, for its author: an `<img>` request carries no bearer token
  (the access token lives in memory, not a cookie), so the lasting address
  answered a Private post's own author with a 404 and every draft's pictures
  broke after a reload. `MediaFacade.postImages(…, signed)` and the summaries'
  `signedDraftCovers` sign exactly when the post is Private; published, it is
  back to lasting addresses (`post-images.e2e.spec.ts`).
- **A presigned image address runs out, so a page left open asks again.**
  Download addresses last `S3_DOWNLOAD_URL_TTL` (an hour) and are signed at
  the start of a quarter-hour window (`storage/stable-signing.ts`), so the
  browser can cache them and every one handed out has 45 minutes left. A
  page holding them calls `refreshSignedLinks` (`core/api/signed-links.ts`)
  with how to reload its list: it reloads when the tab comes back after ten
  minutes hidden, and when an image's `(error)` fires — at most once per
  30 s. The gallery's `imageFailed` and the cards' `coverFailed` outputs
  carry that error up. A new list of signed images needs both.
- **A server-rendered page renders from data resolved before it exists.** The
  browser's first render must match the server's HTML, and anything fetched
  after a component is created lands too late for that. So the public pages
  load through route resolvers and hand the result to the read-only
  presenters, with no store; `sh-comments-section` takes the resolved
  conversation as `initial`. In the browser the resolvers get the server's
  responses back from the transfer cache and fetch nothing.
- **The server's API rewrite is a root interceptor**, registered in
  `app.config.server.ts` through `ɵHTTP_ROOT_INTERCEPTOR_FNS`.
  `withInterceptors` ones run before the transfer cache keys a request, and a
  rewritten URL there made the browser fetch every response a second time.
  `API_BASE_URL` stays `/api` on both sides so the keys match.
- **A public page asks again once it knows the reader is signed in.**
  `App` restores the session after the first render, on public pages only
  (on the OAuth callback a failed refresh would race the handed-over token),
  and shows a guest header until then. The build and post pages then re-read
  as that user: the owner gets their controls, and their own private build
  or draft opens.

**Live at https://spothubfpv.com since 9 November 2026** — a Hetzner CX23
(46.224.2.250, `ssh spothub@…`, root refused) running `deploy/` from
`/opt/spothub`, whose `.env` is the only copy of the production secrets.
Generate those as hex: the database password is spliced into
`DATABASE_URL`, where base64's `/` and `+` break it.

**Backed up nightly, off the box.** Cron runs `deploy/backup.sh` at 03:17 UTC:
a `pg_dump` that must read back, shipped to Cloudflare R2 (`spothub-backups`,
EU jurisdiction, a token for that bucket only) under `db/daily/` and on
Sundays `db/weekly/`, and object storage mirrored to `media/` **additively** —
no `--remove`, so a deletion on the server never reaches the copy. Daily dumps
go after 14 days, weekly after 8 weeks. The off-site half runs in a `backup`
service (the MinIO image for its `mc`, behind the `tools` profile so `up`
never starts it) on the stack's network. `deploy/restore-test.sh` restores the
newest dump **from R2** into a throwaway database and compares every table's
row count with the live one; it passed on the first night's dump. The pinned
MinIO image has a shell and `mc` but **no awk** — write its scripts with `mc
find` and shell expansion. The runbook's "Backups" section has the real
restore, on this box and on a new one.

**Point-in-time recovery is WAL archiving to the same bucket**, with
Postgres's own tools and the MinIO image's `mc` — no WAL-G, no custom
Postgres image. `archive_command` gzips each segment into a local
`walarchive` volume (never a network call, so R2 cannot stall the
database), the `wal-shipper` service moves them to `wal/segments/` every
minute, and `wal.sh base` ships a weekly `pg_basebackup` to `wal/base/`.
`wal.sh check` (hourly) reports a refusing archiver or a segment stuck half
an hour to the backup heartbeat's `/fail`, never success. `pitr-test.sh`
rebuilds from R2 alone in a throwaway container — to the latest moment or
one given — and compares row counts. All of it is off until
`WAL_ARCHIVING=on` and `COMPOSE_PROFILES=wal` are in `.env`; turning it on
restarts Postgres. Runbook: "Point-in-time recovery".

**A failed backup is reported**, not just logged: with
`BACKUP_HEARTBEAT_URL` set (a healthchecks.io check), `backup.sh` pings it on
success and its `/fail` on any error, and the check emails when a failure
arrives or nothing does. **The media mirror lets go of deleted accounts**:
`backup-purge.sh` removes `media/<id>/` for an id no longer in `users`, the
list coming from the database (never from storage) and an empty list removing
nothing. It runs in the MinIO image, so it is shell patterns, no awk or grep.

**Next:** invite a few pilots — the Admin page opens sign-up.

**The media pipeline never lets file bytes reach the API.** The client asks for
a presigned PUT, uploads straight to object storage, then calls commit — which
is the only point the API reads the object. The config file-load feature keeps
to the same rule: the file is read in the browser and its text posted in the
JSON body.

EXIF stripping happens on commit, server-side, because a client can claim to
have done it and a photo taken at a home field is a home address. `sharp`
re-encodes rather than copying, which is what drops the metadata; `rotate()`
runs first so the orientation tag is applied before it is discarded.

**Every image has three versions**, each its own `assets` row: the original,
a 640 px `THUMB`, and a `DISPLAY` version — at most 1600 px, WebP, never
enlarged (`display-version.ts`, shared by commit and backfill). The gallery,
the viewer, a post's body and the blog's cover cards show the display
version and fall back to the original; the original stays for a later
"download original". Unlike a thumbnail, a display version's size is
recorded, so it counts toward the storage limit. Deleting an image takes all
three. Post images have a lasting `/display` address beside `/file` and
`/thumb`. Images from before this got theirs from `DisplayBackfillJob`,
queued at start-up only while something is missing; until then every
display address serves the original (`display-photos.e2e.spec.ts`).

**A browser picks the size**: the gallery, the viewer, build cards, blog
cards and a post's cover carry a `srcset` of the thumbnail and the display
version, with `sizes` for how wide each box really is
(`core/images/srcset.ts`). The widths come from the original's size through
`scaledWidth` in `libs/shared/src/lib/image-versions.ts`, beside the 640 and
1600 edges both sides share, so they match the files. Build and blog cards
get their cover as `coverImage` (`MediaFacade.coverImages`) — build cards
used to load every cover's camera original. **An image's recorded size is
upright** (`uprightSize`): a phone photo taken upright is landscape pixels
with an EXIF orientation of 5–8, and commit used to record the raw sides,
which made a `srcset` describe a portrait photo as landscape. The backfill
corrects the size of every older image it gives a display version.
**While a photo loads, its thumbnail stands in, blurred** (`placeholderUrl`
in `srcset.ts`): in the gallery box and the viewer until that image's
`load` fires, and under a build or blog card's cover for good, since the
cover hides it once painted. Nothing is drawn when the thumbnail is the very
file loading.

The `assets` table is polymorphic on `subject_type`, so parts and repairs get
photos later with a row rather than a table. `build` and `post` exist today;
a subject added to `AssetSubject` without its ownership and visibility
lookups in `prisma-assets.repository.ts` fails to compile.

**Storage CORS is per-environment.** MinIO allows the browser preflight for a
presigned PUT out of the box; R2 and Blob do not and need explicit
configuration for `PUT` from the app's origin. Nothing in the code changes —
which is the point of `StorageGateway` — but the first deploy has to set it.

## Coverage

`npm run coverage` runs the three suites that measure it — the API's unit
tests, its e2e suite, the client's logic tests — and adds their reports
together file by file, because **the API is proven by driving the real app**:
without the e2e run counted, `apps/api/src` measures 15%, and with it, 81%.
All three are rooted at the repository so the same path means the same file in
every report (`scripts/coverage-paths.mjs`).

Each area is then held to a floor in `coverage.thresholds.json`:

| area                       | what it is                                                                  |
| -------------------------- | --------------------------------------------------------------------------- |
| `libs/shared`              | the contracts and their helpers                                             |
| `apps/api/src`             | measured from the unit **and** e2e runs together                            |
| `apps/client (logic)`      | client files with no template beside them — stores, pure helpers, resolvers |
| `apps/client (components)` | everything with a template: counted and shown, never gated                  |

**The floors ratchet.** Each starts at what its area measured and rises as
tests land; `npm run coverage -- --update` rewrites them from a full run.
Lowering one needs a reason in the commit. They stand at 83 / 80 / 88: every
client store, resolver, interceptor and pure helper is covered, so the
remaining 11% of the logic area is the handful of browser-facing functions
named at the end of this section. A single flat target was considered and
rejected: on the API it would only be reachable by mocking repositories —
which this codebase deliberately does not do — and on the client it would force
component tests, when a component here is a thin presenter over signals and its
template is already type-checked by the production build.

Not counted at all, because coverage of them says nothing about whether the
code works: Nest modules (dependency wiring the app fails to start without),
barrels, entities, DI tokens, route tables, `main.ts`. Counting those moves
the number without moving the risk.

**Client tests run on plain Vitest, not Angular's `unit-test` builder**
(`apps/client/vitest.config.ts`). The builder boots a TestBed and a DOM per
file, which logic tests need for nothing — and under Vitest 4 its TestBed init
fails before a test runs. A consequence worth knowing: **a spec must import the
logic, not the component that uses it.** Importing a component file pulls in
Angular Material, whose partially-compiled code then demands the JIT compiler.
That is why `packStats` lives in `pack-stats.ts` beside the component that
renders it, and it is the shape any new logic should take — `timeline-series.ts`
and `crawler-files.ts` (`robots.txt` and `sitemap.xml`, lifted out of
`server.ts`, which is otherwise express wiring) were both split the same way.

**A store is tested by constructing it, not by booting Angular.** Every one is
a class holding signals, so `Injector.create` with a fake API service and
`runInInjectionContext` is the whole harness — `builds.store.spec.ts` is the
pattern. Three things need more than that, and each is contained:

- **`PageMeta` and `StructuredData` write into the head**, so they take a
  stand-in document from `core/seo/__fixtures__/fake-document.ts` — four DOM
  methods, under `__fixtures__` so coverage ignores it. Booting a real DOM for
  those four would cost more than it proves.
- **`ThemeStore` creates an `effect`**, which outside an application asks for
  `ɵEffectScheduler` and `ɵChangeDetectionScheduler`. Its spec provides a
  scheduler that collects effects and runs them on demand, which is also what
  lets it check what the store applied.
- **Anything reading `window` or `navigator`** (`DeviceLocation`, the object
  URLs `PhotosStore` makes for a preview) uses `vi.stubGlobal`, undone in
  `afterEach`.

What is deliberately **not** covered: the presigned PUT in `PhotosApi` and
`FlightLogsApi` (an `HttpRequest` against storage, reporting progress) and the
textarea functions in `markdown-edits.ts`. Those are the browser's work, and
the rule for this suite is logic, never UI.

## Verification

Lint and typecheck both pass, but **neither checks Angular templates** —
`tsc --noEmit` does not compile them. Only `nx build client` catches a template
reading a property that no longer exists. Run the production build before
calling a UI change done; two template errors have reached a commit this way.
