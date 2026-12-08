# Changelog

All notable changes to this project are documented in this file. The format
is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.4.1] - 2026-12-08

### Security

- sitrep now requires Go 1.27.5. Go 1.27.4 fixed a crash of the HTTP/1
  server caused by a race in `MaxBytesReader` (GO-2026-6859), which
  sitrep's request handling reaches. Binaries built with Go 1.27.3 or older
  are affected.
- ws 8.23.1, used by Happy DOM, fixes unbounded memory use by automatic
  pong responses (GHSA-37g9-w4hg-h9qr). minimatch 11.0.11, used by ESLint
  and typescript-eslint, fixes GHSA-g3hv-75wg-m249 and GHSA-c859-jr93-m5j4.
  Neither is part of a release build.

## [0.4.0] - 2026-11-09

### Added

- Postmortems: an incident can have a long Markdown text written after it,
  shown above the timeline on the incident's page. Lists mark the incident
  with a tag and show the postmortem's excerpt like that of an update. The
  Atom feed carries an excerpt with a link to the incident; incidents.json
  lists it among the updates, marked with `"postmortem": true`. Saving a
  postmortem makes a finished incident public again for seven days and
  restarts its retention.

### Changed

- The "View incident" link in Atom feed entries opens in a new tab.

## [0.3.1] - 2026-11-09

### Security

- go-jose 4.1.9 fixes excessive CPU use when parsing crafted RSA keys in
  JWKs (GHSA-mgcc-cww5-fp2q). This affects instances with single sign-on.
- vue-i18n 11.4.18 fixes two escaping flaws of its `escapeParameter`
  option (GHSA-83rm-6c8r-g728, GHSA-8rc2-428q-7ww3). sitrep does not use
  that option and was not affected.
- Vite 8.3.7 and Happy DOM 21.0.4 fix advisories in the dev server and the
  test environment (Vite: GHSA-698v-4r3x-3vcv, GHSA-r825-w8mm-5pxw,
  GHSA-587h-7wmj-h5pm, GHSA-vfpm-58rq-9qcg, GHSA-9jrq-w75r-8gcw,
  GHSA-rq7h-c2jc-7f22; Happy DOM: GHSA-834v-8h66-3h79,
  GHSA-c8p4-j97h-3vg8, GHSA-5fpq-26gf-qwcr). Neither is part of a release
  build.

## [0.3.0] - 2026-10-16

### Added

- Overrides for chart series: series whose label has a given value get
  their own unit, decimals, axis and color, e.g. requests per minute on a
  right axis next to response times. Charts with two axes name the series
  above each axis. The color picker offers a dark, a base and a light shade
  of each palette hue, and custom colors.
- A status page can show its logo in place of its name in the header.

### Changed

- On large screens, the previews of the panel editor and their buttons sit
  beside the form and stay in view while scrolling it.
- The titles of status pages end in "· Status".

### Fixed

- The title of a status page's not-found page names the status page, not
  the landing page.

## [0.2.1] - 2026-10-12

### Changed

- Success notifications and tags use a darker green with white text.
- The logo on status pages links to the overview.
- The author and the controls of an incident's updates sit at their top
  right.
- The status dots in the console's sidebar sit at the right of their items.
- Forms in the console are wider on large screens.
- In the console's preview, the controls of status panels sit at the right
  of their rows.
- Moving a panel in the console's preview outlines it, and fades the
  incidents and the panels of other types while dragging.

### Fixed

- Markdown editors and multi-line text fields grow with their text.

## [0.2.0] - 2026-10-05

### Added

- Accounts, created at the first sign-in. The first account of the active
  auth provider becomes the instance's owner.
- Roles: responders and maintainers per status page, admins and owners
  for the instance. Maintainers manage the members of their status pages
  and owners all accounts, adding them by email address or by username.
- `sitrep grant-owner` makes an account an owner when no owner can sign
  in any more.
- `SITREP_OIDC_GROUP` names the group whose members may sign in.

### Changed

- `SITREP_TRUST_PROXY` takes the IP addresses and CIDR networks of the
  trusted proxies. Only their `X-Forwarded-*` headers are honored, and the
  client address is the last `X-Forwarded-For` entry that is not one of
  them.
- The login throttle counts IPv6 addresses per /64 network.
- Removing a user from the users file ends their sessions.
- Deleting an account replaces its name in incidents with "System".
- Single sign-on keeps the email address only if the identity provider
  verified it.
- **Breaking:** signing in no longer grants every permission. Upgrading
  makes everyone with an unexpired session an owner, so sign in shortly
  before upgrading; everyone else needs an owner or a maintainer to
  grant them a role.

### Deprecated

- `SITREP_OIDC_ADMIN_GROUP`, replaced by `SITREP_OIDC_GROUP`.
- `SITREP_TRUST_PROXY=true`, which trusts every client. List the proxies'
  addresses instead.

### Fixed

- Rendered Markdown is cached, so status pages, incidents and feeds no
  longer render every update for every request.
- CONNECT requests to a base domain no longer crash.
- Localized inputs no longer disappear when the language they show is
  disabled.

## [0.1.0] - 2026-10-05

### Added

- `sitrep serve`, configured by environment variables and dotenv files.
- `sitrep hash-password` for argon2id hashes in the users file.
- Embedded BBolt database with schema version and file lock.
- German and English catalogs; adding a language means adding a file.
- Host and path routing for the landing page, the admin console and status
  pages, with canonical, language-prefixed URLs and redirects.
- Admin sessions with CSRF protection, sign-in by username and password,
  and login throttling per username and per client address.
- Admin console frame: login screen, sidebar, theme and language switchers.
- Instance settings for languages and the default color scheme.
- Data sources with pluggable types, secrets encrypted at rest and bound to
  the data source's URL, connection tests and a console form generated from
  each type's fields.
- The Prometheus data source type with a read-only discovery proxy, and a
  PromQL editor with autocompletion in the console.
- Status pages with time zone and color scheme, created and edited in the
  console.
- Stat, status and chart panels, polled on schedules and cached in memory,
  with previews in the panel editor.
- Public status pages with a status banner, panels and charts, refreshed
  incrementally; the console's preview orders panels by drag and drop or
  keyboard.
- Incidents with a timeline of Markdown updates, managed in the console and
  shown on status pages, shaded in charts and listed in an archive.
- An Atom feed per language and incidents.json, readable cross-origin by
  each status page's allowed origins.
- Retention that deletes finished incidents after a status page's number of
  days.
- Imprint and privacy statement for the instance and per status page, as
  Markdown text or link, with localized URLs, and a landing page text.
- Brand colors and sanitized SVG logos for status pages, and a favicon in
  the color of the status.
- Offline and paused status pages; paused pages are not polled.
- Export and import of status pages as YAML files.
- Sign-in by OpenID Connect, limited to the members of an admin group, with
  localized notices for failed sign-ins on the login screen.
- `/tls/authorize` for reverse proxies with on-demand TLS, which confirms
  the base domains and the hosts of existing status pages.
- A status page can be promoted to start page of the base domains; its own
  route redirects there.
- `sitrep healthcheck`, which exits with 0 if the server's `/healthz`
  answers 200.
- A Dockerfile for a distroless image with a health check, published for
  amd64 and arm64 to `ghcr.io/digineo/sitrep` after CI passes: as
  `latest-dev` from the main branch, as `latest` and the tag from release
  tags.
- `sitrep version` prints the release tag, commit and build date, which
  `make build` and the image embed. `sitrep serve` logs them on startup,
  the console shows them below the signed-in admin.

[Unreleased]: https://github.com/digineo/sitrep/compare/v0.4.1...HEAD
[0.4.1]: https://github.com/digineo/sitrep/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/digineo/sitrep/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/digineo/sitrep/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/digineo/sitrep/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/digineo/sitrep/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/digineo/sitrep/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/digineo/sitrep/releases/tag/v0.1.0
