# Changelog

All user-facing API coverage changes for this project are tracked here.

## [1.0.3] - 2026-11-30

### Changed
- Update several dependencies to address recent CVEs. Note that Tomcat currently does not have a release that resolves CVE-2026-133325, but they plan to resolve it in 11.0.30.

## [1.0.2] - 2026-10-17

### Changed
- Migrated `pushover-client-servlet` to Jetty 12 `ee10`, `jakarta.servlet-api` from `5.0.0` to `6.0.0` (Jakarta Servlet 6.0).

### Added
- Live async acknowledgement integration coverage for the servlet callback adapter hosted on Tomcat, alongside the existing Jetty-hosted test (renamed to `PushoverClientServletJettyAsyncIT` for clarity)

## [1.0.0] - 2026-10-15

### Added
- Delivery Groups API support via `/1/groups.json` with typed models: create, list, retrieve, add/remove members, disable/enable members, and rename
- Subscription migration API support via `POST /1/subscriptions/migrate.json` with a typed response exposing the new `subscribed_user_key`
- Live integration coverage for the full group lifecycle (create, list, retrieve, add member, disable, enable, rename).

### Changed
- README scope now covers the complete documented Pushover API surface; the Groups administration and Subscription exclusions are removed
- Enriched project metadata (description, organization, issue management, CI management) and added per-module descriptions for a richer Maven Central / mvnrepository listing
- Introduced a common `PushoverResponse` interface implemented by every success response record, so the transport layer reads `status` and `request` uniformly instead of using per-type dispatch

## [0.9.0] - 2026-10-10

### Added
- Glances API support via `POST /1/glances.json` (`sendGlance`) with typed `GlanceRequest`/`GlanceResponse` models, client-side validation (at least one data field, 100-char text limits, `percent` 0-100), and unit coverage

### Changed
- README scope is now explicit: the **Groups administration** and **Subscription**

## [0.8.0] - 2026-10-09

### Changed
- Renamed the Maven `groupId` from `org.chrisbarbati` to `dev.chrisbarbati` and the Java packages from `org.chrisbarbati.pushoverclient*` to `dev.chrisbarbati.pushoverclient*`, matching the `chrisbarbati.dev` domain used as the Maven Central namespace
- Updated `Automatic-Module-Name` values to `dev.chrisbarbati.pushoverclient[.servlet/.jetty/.tomcat]`
- Note: this is a breaking coordinate/import change for early consumers; both the groupId and all import statements must be updated accordingly

## [0.7.1] - 2026-10-09

### Changed
- Upgraded `pushover-client-jetty` to Jetty `12.1.10` and migrated `JettyCallbackHandlers` to the Jetty 12 core `Handler` API (`boolean handle(Request, Response, Callback)`)
- Replaced the removed Jetty `HandlerCollection` with `Handler.Sequence` in the host-managed callback example and its unit tests
- `JettyCallbackServer` remains compatible unchanged; the `pushover-client-servlet` module keeps its test-scoped Jetty 11 dependency since its public API is servlet-only

## [0.7.0] - 2026-10-09

### Changed
- Refactored `PushoverClient` internals into package-private collaborators (`HttpTransport`, `RequestValidator`, `MessageFieldsBuilder`, `ReceiptLifecycle`) so the single public facade is unchanged while implementation details stay out of the public API surface
- `parseResponse` now preserves the HTTP status when a non-JSON error response body is received (for example a proxy-generated HTML error page), raising `PushoverApiException` with the status instead of a generic parse failure
- Added `Automatic-Module-Name` to every module so the jars have stable Java Platform Module System names without requiring `module-info.java`
- Added the Maven Wrapper (pinned Maven 3.9.11); build commands in the README and CI now use `./mvnw`
- Switched to `maven.compiler.release=17` for reproducible compilation

### Removed
- The command-line `Main` demo class that previously shipped inside the `pushover-client` jar; the quick-run flow is now covered by the README `SendMessageExample` snippet

### Documented
- Security note describing how the app token is transmitted (form field for POST, `token=` query parameter for GET endpoints) and the corresponding logging/proxy considerations
- Async resource-usage note describing that polling receipts intentionally block one executor thread per pending receipt, and how to size the caller-supplied `ExecutorService` accordingly
- Added `pushover-integration.properties.example` as a tracked template for the gitignored integration test configuration

## [0.6.0] - 2026-05-23
### Added
- User/group validation support via `POST /1/users/validate.json`
- Validation response model exposing returned `devices` and `licenses` arrays
- MockWebServer and opt-in live integration coverage for configured user/group validation flows

### Changed
- HTTP 2xx responses that still report `status=0` now preserve API-provided `errors` when available before raising `PushoverApiException`
- README scope and usage examples now include verification-only user/group support while keeping group-management APIs out of scope

## [0.5.0] - 2026-05-23
### Added
- GitHub Actions automation that runs the full Maven reactor on every push and pull request
- Stable GitHub releases on successful pushes to `main`, published once per root `revision` as `v<revision>` and refreshed in place when `main` is rebuilt without a revision bump
- Separate moving `rolling-main-prerelease` GitHub prerelease updates on each successful push to `main`, including built module JAR assets
- Optional `pushover-client-tomcat` module with embedded `TomcatCallbackServer` support for self-managed async callback lifecycle
- Live async acknowledgement integration coverage for the optional Tomcat callback-server module using the existing async integration properties

### Changed
- Project versioning is now centralized through the root Maven `revision` property to support shared release metadata across modules and GitHub automation
- GitHub release asset staging now includes all shipped module JARs, including the optional Tomcat callback-server artifact
- README module and lifecycle guidance now includes the optional Tomcat callback-server artifact alongside the existing servlet and Jetty integrations

## [0.4.0] - 2026-05-21
### Added
- Multi-module layout separating the core client artifact from optional servlet and Jetty callback integration artifacts
- Generic host-managed servlet callback adapter via `CallbackServlets` in the optional `pushover-client-servlet` artifact
- Shared callback payload parsing in core so servlet and Jetty callback adapters reuse the same form-decoding logic
- Jetty-native host-managed callback handler support via `JettyCallbackHandlers` in `pushover-client-jetty`
- Live async acknowledgement integration coverage for the optional servlet callback adapter using the existing async integration properties

### Changed
- `sendEmergencyMessageAndAwaitCallback(...)` now works with either host-managed callback URLs (`request.callback(...)` / `AsyncReceiptProperties.defaultCallbackUrl(...)`) or a self-managed `CallbackServer`
- README lifecycle guidance now distinguishes when to choose host-managed callback mounting versus self-managed `CallbackServer` lifecycle

## [0.3.0] - 2026-05-19

### Added
- Async emergency receipt polling via `sendEmergencyMessageAndAwaitAcknowledgement(...)`
- Async emergency callback handling via `sendEmergencyMessageAndAwaitCallback(...)`
- Constructor-level `AsyncReceiptProperties` for polling interval, future expiration defaults, default callback URL, and callback-conflict warning control
- `CallbackServer` abstraction with initial `JettyCallbackServer` implementation
- Callback payload model for form-encoded Pushover callback POST bodies
- Pending-future cleanup on success, expiration, cancellation, and error paths
- Unit coverage for async polling, callback delivery, callback override behavior, timeout overrides, and cancellation cleanup
- Separate opt-in live integration tests for interactive async polling and callback acknowledgement flows

## [0.2.0] - 2026-05-17

### Added
- Receipt lifecycle support for `GET /1/receipts/{receipt}.json`
- Receipt cancellation support for `POST /1/receipts/{receipt}/cancel.json`
- Tag-based receipt cancellation support for `POST /1/receipts/cancel_by_tag/{tag}.json`
- Receipt response models covering documented acknowledgement, expiration, delivery, and callback fields
- MockWebServer coverage for all new receipt endpoints and failure mapping
- Opt-in live integration coverage for the combined emergency receipt lifecycle flow
- Versioned changelog tracking implemented API coverage over time

## [0.1.0] - 2026-05-14

### Added
- Core message sending via `POST /1/messages.json`
- Optional message parameters including emergency callbacks and tags
- Multipart and Base64 attachment submission
- End-to-end encryption support for supported message fields
- Sounds lookup via `GET /1/sounds.json`
- Application usage limits lookup via `GET /1/apps/limits.json`

