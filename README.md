# Nodebucket

An Angular task board with an Express/Node.js backend and MongoDB-compatible
storage. Originally built as WEB 450 coursework by Andres Macias.

The Azure version is a **shared public demo**: enter **1007** to add, move and
remove sample tasks. All visitors share the same board. This is not a private
account system; do not enter personal information.

**[Open the live demo](https://gsc-nodebucket-student-be.azurewebsites.net/)** ·
[Portfolio](https://andresmacias-dev.github.io/)

## Try it

1. Open the demo with employee ID **1007**. This is a demo selector, not a password.
2. Add a sample task (3–35 characters), then drag it between **Todo** and **Done**.
3. Reload to verify persistence, then delete your sample task.

The board supports up to 50 tasks. Another visitor may change it while you are
using it; conflicting saves display an error and reload the latest board.

## How it works

```text
Angular browser app → /api → Node.js Express on App Service → Cosmos DB (MongoDB API)
                              ↳ historical Azure Functions adapter retained
```

- **Frontend:** Angular 22, TypeScript, Angular Material, and CDK drag-and-drop.
  Angular services load tasks and send create, move/reorder, and delete requests.
- **API:** `server/tasks.js` implements the task operations shared by the local
  Express adapter and the historical Azure Functions adapter. Only the fixed demo
  employee document is accessible.
- **Persistence:** Mongoose stores task subdocuments in the `todo` and `done`
  arrays of one `employees` document. Seeding creates that document only if it is
  absent, so restarting the app does not erase tasks.
- **Concurrent editing:** each move sends the board version the visitor loaded.
  The API rejects stale versions and Mongoose protects the subsequent save. This
  prevents an older tab from silently undoing another visitor’s move.
- **Validation:** the API checks task length, IDs, permitted operations, request
  size, and the 50-task limit. Writes require JSON. Rate limits apply per running
  process/Functions instance, not per authenticated user.

| Location                                            | Purpose                                           |
| --------------------------------------------------- | ------------------------------------------------- |
| `src/app/pages/home/`                               | Task board and interaction state                  |
| `src/app/shared/services/`                          | Angular API clients                               |
| `server/tasks.js`, `server/models/`                 | Task operations and data model                    |
| `server/app.js`                                     | Express adapter for local preview and App Service |
| `server/function-handler.js`, `server/functions.js` | Historical Azure Functions adapter                |
| `server/database.js`                                | Database connection and non-destructive seed      |
| `server/test/`                                      | Database integration tests and disposable preview |
| `infra/`, `.github/workflows/azure.yml`             | Historical hosting configuration and CI checks                   |

Azure App Service Free (F1) now serves the frontend and Express API under Azure for Students. Cosmos DB provides MongoDB-compatible storage. GitHub Actions validates source and builds the historical package; it does not publish to the retired Static Web Apps host.

## Local development

Use Node 22.22.3 or newer within Node 22 (`.nvmrc`):

```sh
npm ci
npm ci --prefix server
npm run build
npm run preview
```

The preview runs at `http://127.0.0.1:3107` using a disposable local MongoDB
instance. It downloads a MongoDB test binary on first use and deletes the local
database on shutdown. It never connects to Azure or the original database.

For an existing local MongoDB database, copy `.env.example` to `.env`, set its
connection string, create the `employees` collection, and run `npm run dev`.
The server seeds one demo document without overwriting its tasks on restart.

## Verification and packaging

```sh
npm audit
npm audit --prefix server
npm run test:server
npm run test:ui
npm run build
npm run package
```

The package contains the built frontend and the independently locked production
backend. Angular build tooling, test databases, credentials and Git history are
excluded. Integration tests cover persistent task operations, malformed requests,
concurrent edits (including stale browser tabs), task limits, JSON validation,
and request throttling. Vitest tests cover opening the demo, submitting board
versions, preventing duplicate saves, and real Angular/Material template
rendering. Tests use jsdom; Chrome is not required.

Angular 22 and its UI libraries use patched, locked dependencies. CI audits the
complete frontend toolchain and the independently locked API. A clean audit covers
known dependency advisories, not every possible application vulnerability. See
the setup guide for limits.

## Framework maintenance

The frontend uses Angular 22.2, Material/CDK 22.2, TypeScript 6.0,
and Angular’s application builder. Native CSS replaces retired Flex Layout.
NgModules, zone-based updates, the original routes, and the existing API remain.
The build output stays in `dist/nodebucket`, preserving local and Azure packaging.

The npm overrides pin Vite 8.3.8 and the Angular CLI’s MCP SDK 1.32.1 and semver 7.8.6 to patched compatible versions. Recheck those overrides when upgrading the CLI.

## Azure setup and deployment

The current demo is separately published on Azure App Service Free (F1), using
the student subscription and a shared Cosmos DB Free Tier account with scoped
credentials. It may be slow to wake after inactivity.

The former Static Web Apps deployment is retired. The [historical setup guide](docs/azure-setup.md)
and legacy packaging recipe remain for reference; do not use them to provision a new
host. The App Service runtime contains a separate deployment overlay. Rebuild for
Node 22/Linux with the exact tested backend production dependencies and the built
frontend, verify the actual App Service entry point, health route, CSP and demo board
before release, and retain the known-working scoped app settings. The current CI runs
checks only. No automatic deployment or Azure provisioning is configured by this change.

## Credentials and limitations

`MONGODB_URI` is a server-only Azure application setting. The historical Static Web Apps deployment token is not used by the current App Service. Keep real values out
of source and the browser; local `.env` files are ignored. Cosmos uses its MongoDB
API here, not a separately hosted MongoDB Atlas cluster.

There is no private-account authentication, real-time synchronization, or task
history. The browser cookies are display/navigation conveniences, not access
controls. A private multi-user version would require an authentication and data
ownership design. Subscription or free-tier limits may interrupt Azure hosting; keep the spending limit enabled and do not upgrade automatically.

The original database config was removed from current code. Rotate any old
credentials that were committed; the old values remain in Git history.

## Shared demo database and 96-hour retention

The restored demos share a Cosmos DB Free Tier account with scoped credentials.
The public sample board is shared; use fictional tasks only. The app's expiry
policy is designed around a 96-hour visitor task window, but scheduled GitHub
cleanup is currently paused. Physical deletion by a fixed deadline is not
guaranteed. Permanent fictional examples remain protected.

## Productivity studio interface

The interface uses a graphite and warm-paper workspace with lilac accents, a compact task board, tactile task slips, and a completion indicator calculated from the current Todo and Done lists. The asymmetric demo entry, About, Contact, and missing-page views share the same visual system. All UI typography and decorative artwork are local/system resources; no paid assets or animation service is required. Existing About photography retains its attribution.

Tasks can still be dragged with Angular CDK. Each task also has a keyboard- and touch-accessible Complete or Back to Todo button that uses the same versioned API operation. Creation, deletion confirmation, disabled pending states, and polite status feedback remain available. Animations respect reduced-motion preferences. The sample contact details and company story are explicitly labeled fictional.

This redesign does not change the API, MongoDB collections, 50-task bound or permanent sample protection. It installs no new dependencies.

### Coordinated frontend updates

Use Node.js 22.22.3 or newer in the Node 22 release line. The frontend uses Angular 22 with TypeScript 6.0; Angular, Material/CDK, and (where used) ngx-cookie-service must stay compatible. Dependabot groups their minor/patch updates. Future framework majors require a reviewed `ng update` migration, and TypeScript 6.1+ is deferred until the Angular compiler supports it. Other compatible updates and security scanning remain enabled.

Before merging an upgrade, require the pull-request workflow to pass dependency audits, existing tests, and the production build. App Service publication is separate and must verify the actual production artifact. Do not automatically re-enable the paused cleanup.

PrimeNG has been removed: inline messages use Angular templates, tables use semantic HTML, confirmations use Angular Material, and BCRS charts use Chart.js directly. These replacements require no license key, paid account, or annual renewal.
