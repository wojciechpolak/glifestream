# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Entries for versions up to and including 1.4 were reconstructed retroactively
from the Git history and are intentionally high-level.

## [Unreleased]

## [2.2.1] - 2026-12-19

### Changed

- Updated Python and frontend dependencies, including Pillow 13.

### Fixed

- Run CI checks on Ubuntu 24.04 to keep the Playwright browser tests on a
  supported platform.
- Include an issuance time and a unique token ID in Magic Link SSO test
  tokens.

### Security

- Updated Django to 6.1.4, dnspython to 2.9.2, oauthlib to 4.0.1 and
  soupsieve to 4.0 to address Dependabot alerts.
- Updated the frontend development dependencies Vite to 8.4.4 and `ws` to
  8.23.4 to resolve findings reported by `npm audit`.

## [2.2.0] - 2026-10-14

### Added

- Four new themes, each following the system's light or dark mode:
  `broadsheet`, the front page of a newspaper; `phosphor`, a green terminal
  that prints on green-bar paper in light mode; `riso`, a
  risograph-printed zine; and `dotfiles`, a riced terminal, with tmux's
  status line on top and the entries as vim buffers. They load nothing from
  other sites: their text is set in system fonts, and `riso` carries Anton
  (SIL Open Font License) for its headings as a WOFF2 of its own. On a wide
  screen `broadsheet` lays the stream out as a front page: the lead story
  across, the others in two ruled columns. `default` stays the theme a site
  starts with.
- With more than two themes, "Change theme" opens a small list of them, with
  the one in use checked, instead of stepping to the next theme on each
  click. With two, it still switches to the other one.
- The top bar marks its link to the page shown, Home, Public or Settings,
  with `aria-current="page"`, which a screen reader announces and a theme
  can draw.
- `THEMES` picks the themes a visitor can switch between, and
  `DEFAULT_THEME` the one a visitor starts with, from the environment. A theme
  of your own in `RUN_DIR/static/themes/<name>/` needs only its name in
  `THEMES`: its pipeline bundle is made for it. `manage.py check` reports an
  empty `THEMES`, a name a theme cannot go by and a `DEFAULT_THEME` that
  `THEMES` lacks.
- An entry can fold to lines of its own: "Fold long entries" among the
  composer's more options, for a new post or an edited entry, overrides the
  reader's preference and the site default. 0 never folds the entry; empty
  leaves it to them.

### Fixed

- On a phone, where the top bar is pinned, the keys j and k, and the other
  jumps to an entry or a form, no longer leave it under the bar.
- In the `default` theme, a sidebar taller than the window, as one with many
  services and lists is, hid its bottom, "Change theme" among it, until the
  stream ended. It is now pinned by its bottom, so all of it scrolls into
  view; one that fits stays pinned by its top as before.
- Behind a proxy that ends TLS, such as Cloudflare, links to the site itself
  started with `http://`: in the Atom and JSON feeds, in the friends' login
  and in the OAuth redirect URI shown in settings. `SECURE_PROXY_SSL_HEADER=1`
  makes Django take a request that the proxy marks with
  `X-Forwarded-Proto: https` for an HTTPS one. The bundled nginx template
  passes that header on, and `docker-compose.yml` passes the setting to the
  app.

### Security

- The initial administrator no longer gets the password `admin`.
  `create_initial_user` takes it from `INITIAL_ADMIN_PASSWORD` or generates
  one and prints it once, so a Docker Compose start still needs no setup. An existing account that still has `admin` gets a new password the
  same way at the next start. Until the forced password change is done, the
  admin site is closed too.
- Markup from remote services is escaped or sanitized where it was stored or
  shown as it came: Mastodon and PixelFed statuses and their repost
  attribution, Bluesky facets and embeds, Flickr and YouTube media, web feed
  titles, and links whose scheme is not HTTP(S). Video and audio players are
  built through DOM APIs, not from markup with the media ID put in.
- A remote image of more than 25 megapixels is not decoded.
- The WebSub challenge is answered as plain text, and only for a subscribe or
  an unsubscribe.
- A search keeps the stream's own filters. An anonymous visitor's search
  found drafts, inactive entries and entries of services kept off the home
  stream.

## [2.1.0] - 2026-10-10

### Added

- An Upgrades tab in settings brings old entries up to today's markup. It
  shows each entry before and after, and changes nothing until the owner
  applies it. Dates stay as they are, and every upgrade can be reverted.
- YouTube and Vimeo upgrades: a 320×180 thumbnail without black bars, an
  `https://` link, no dead Flash media. Entries that only change markup can
  be applied at once. A video the provider no longer has can be replaced
  with another copy, found from the review page.
- A music card for posts about a track: cover, title, artist, a YouTube
  player and search links to Spotify, Apple Music, YouTube Music, Deezer,
  Tidal and Bandcamp. The composer adds one from its "Music track" fields.
- A Music upgrade turns old thesixtyone.com and Spotify posts into music
  cards.
- The editor shows a post's videos as players. A video address pasted on
  its own becomes one at once, and the video button puts another video in
  the selected player.
- A live preview under the composer shows the post, or the entry being
  edited, as the stream will show it, while it is written.
- The editor shows a post's music card as it will look, and the "Music
  track" fields edit it. Editing a post keeps its class, which can be
  changed too.
- Editing an entry shows and saves its "draft" and "friends only"
  checkboxes. The class of an imported entry shows as locked.
- An "HTML source" button in the editor shows the HTML a post will be saved
  with, to change; publishing the post saves it.
- A "Videos in posts" upgrade brings the players in posts up to date and
  can give a post another copy of a video that is gone.

### Changed

- Video players carry `data-id` instead of `id`. A `user-scripts.js` that
  looks a player up by `id` should use `data-id`.
- The Media RSS of a post's YouTube video points at its embed player, not
  the Flash one YouTube no longer serves.
- On a screen 920px wide or narrower the top bar has one menu button. Its
  menu shows the full e-mail address and the links with their labels,
  instead of a cut-off address and bare icons.

### Fixed

- Editing a post no longer turns its videos into linked pictures, and the
  editor shows the post's pictures instead of broken images.
- The Docker container makes the media directories writable for Gunicorn on
  every start, not only on the first. On an older installation the web
  process could not save thumbnails, for example for an upgrade preview.

## [2.0.0] - 2026-09-30

Covers everything since the `v1.4` tag (March 2021). This is a large span of
work, so only the significant changes are listed.

### Added

- Mastodon support, including OAuth 2.0 authentication, context cards with
  reply hydration, and video embeds.
- Bluesky/ATProto support, including native video embeds, reposts in the home
  timeline, context cards with reply hydration, and improved linkification and
  media expansion.
- PixelFed support.
- GitHub support, for a user's public activity or, with an OAuth 2.0 token or
  a personal access token, the activity they follow. Settings picks what to
  import: new repositories and releases by default, and stars, forks, pull
  requests, issues and pushes on request. Unchecking a kind hides its entries
  already imported. Releases published by automation are included.
- Dark Mode.
- Progressive Web App (PWA) support and Web Share integration.
- Mastodon and Bluesky in the share box. Mastodon goes through
  `share.joinmastodon.org`, which asks for the reader's server.
- Docker-based deployment: Dockerfile, Compose setup, a separate Nginx service,
  and a GitHub Actions workflow publishing container images with build
  attestations.
- Worker daemon that replaces cron-driven fetches, with a retry-capable fetch
  scheduler and improved fetch failure handling.
- Service status tab in user settings.
- Fetch retries with backoff. A temporary failure is retried after one minute,
  doubling on each further failure up to the service's interval, and a longer
  `Retry-After` from the remote wins. A failure that retrying cannot fix waits
  at least a day. The status tab shows how many times in a row a service has
  failed. `FETCH_RETRY_BASE_SEC` and `FETCH_TERMINAL_DELAY_SEC` set the delays.
- A fetch timeout, `FETCH_JOB_TIMEOUT_SEC` (15 minutes by default). A service
  whose fetch hangs no longer stops the worker from fetching the others; it is
  recorded as timed out and retried with backoff.
- Magic Link SSO as the new backend for the "Friends Only" mode.
- `--uploads-list-orphans` (also `manage.py worker_cleanup`) reports uploaded
  files that no entry, `Media` row or template of the owner uses, such as the
  files of a deleted selfpost. It only lists them: gLifestream never moves or
  deletes an upload. The worker runs the report monthly and prints it to its
  log, with a warning when most uploads look unused, which points to a
  database that does not match `MEDIA_ROOT`.
- `docs/ARCHITECTURE.md`, describing the module layers, what each module owns,
  and how requests, imports and WebSub pushes move through the code. The layers
  are checked with `import-linter` (`uv run lint-imports`), in
  `./scripts/check` and in CI.
- `INSTALL.md` covers backups, upgrades with and without Docker, systemd
  units for the web process and the worker, and the worker's maintenance
  schedule (`WORKER_MAINTENANCE_JOBS`), which replaces the crontab older
  versions needed.
- Forced password change flow for initial admin accounts.
- `./scripts/bootstrap`, a one-command local setup. It installs the
  dependencies, writes a `.env` with random secrets, migrates the database,
  compiles translations, creates the media directories and the initial admin
  user. It is safe to run again and never overwrites an existing `.env`.
- A welcome entry for new installations, with first steps and a video player,
  instead of a bare "Hello, World!". `manage.py load_initial_data` loads it with
  the starting services into an empty database, both in Docker and in
  `./scripts/bootstrap`; `--no-welcome` leaves the entry out. A new
  installation also gets a starting About box and copyright footer
  (`user-about.html`, `user-copyright.html` in `run/templates/`). In the
  Compose stack `FEED_AUTHOR_NAME` defaults to "gLifestream" instead of
  "YOUR NAME".
- Test infrastructure: pytest suite, Playwright E2E coverage (including OAuth
  and Bluesky service flows), optional visual regression testing, and coverage
  reporting.
- Static analysis and typing: type hints throughout, mypy, the `ty` checker, and
  Ruff.
- GitHub Actions CI (`pr-checks.yml`) and automated dependency updates via
  Dependabot.
- Support for additional image formats and a reworked thumbnail pipeline.
- Reblog filtering and an entry link shortcut in the admin view.
- Long entries fold behind "Show more" on the timeline. Preferences sets the
  height in lines; `FOLD_LINES` sets the default. An entry alone on the page
  never folds.

### Changed

- Migrated to Python 3 only; dropped the Six compatibility layer.
- Upgraded Django from 2.2 through 3.x, 4.2 and 5.x to Django 6.
- Switched the dependency manager to uv (previously Poetry and
  `requirements.txt`).
- Replaced uWSGI with Gunicorn.
- The share box shares to X (`x.com`) instead of Twitter, and uses the
  current Facebook and Reddit share URLs. The `share-twitter` icon class now
  shows the X logo.
- Rewrote the default layout and switched to Font Awesome; refreshed the default
  theme.
- Modernized the Django settings module.
- Renamed PubSubHubbub support to WebSub.
- Upgraded Markdown to v3.
- Refactored the stream index view and the settings views into smaller modules,
  and split `worker.py` into a package.
- Moved entry persistence out of the provider adapters into the new
  `glifestream.ingestion` package. Providers now yield `Candidate` and
  `NormalizedEntry` values. `ingest()` decides whether to create, update or skip
  each entry, stores it with its media in one transaction, and returns an
  `ImportResult`, which the fetcher logs after every fetch. Stored data is
  unchanged.
- Improved mobile stream interactions.
- Rewrote the page script in strict TypeScript without jQuery, built with
  esbuild from `frontend/`. Building needs Node.js; running the site does not.
  The lightbox is now PhotoSwipe 5, and the rich editor Tiptap 3, both bundled
  from npm. Tiptap replaces Quill, which has had no release since 2024.
  Editing an entry Quill wrote keeps its lines, lists, alignment, pictures
  and videos; the toolbar no longer offers font, size, colour, indent or
  text direction.
- `user_alter_html` in `user-scripts.js` receives either the stream element or
  an array of the entries continuous reading added, no longer a jQuery set.
  Entries that continuous reading adds no longer run the scripts in their
  content.
- Pages send a Content Security Policy that allows scripts only from the
  static files. For now it only reports, in the browser console, what it would
  block. Set `CONTENT_SECURITY_POLICY=enforce` to block it, once an inline
  `<script>` in `user-scripts.js` or another template override carries
  `nonce="{{ csp_nonce }}"` and no template relies on inline event handler
  attributes. A later release will enforce it by default; `off` sends no
  policy.
- The templates hand the page script its data as JSON in `json_script`
  elements, and the script loads with `defer`. The inline `settings`,
  `stream_data` and `gettext_msg` globals, and the `i18n.html` template that
  defined `gettext_msg`, are gone; a user script can read
  `JSON.parse(document.getElementById('gls-config').textContent)` instead.
- The Docker container stops at the first startup step that fails, such as
  `migrate` or `collectstatic`, with that step's error. It used to start
  anyway and fail later, for example with a worker missing a database column.
- Settings no longer offers Twitter for a new service, as its API v1.1 is
  gone. An existing Twitter service can still be edited.
- The Authorization select offers only the methods a service supports.
- A service saved without a class gets one the themes have an icon for:
  `sms`, `photos`, `videos` or `code`, depending on its API.
- A fetch that fails for a known reason, such as a rate limit, logs one line
  instead of a traceback. `worker.py` still fetches the other services and
  exits with 1.
- The Compose stack runs without a checkout:
  `curl …/docker-compose.yml | docker compose -f - up` in an empty directory.
  The Docker settings moved to `glifestream.settings_docker`, and
  `run/settings_docker.py` imports them; the first start writes that file to
  an empty `run/`, and an existing one is used as before. A
  `DJANGO_SETTINGS_MODULE` set on the container now wins over it. The nginx
  template moved to `conf/docker/nginx/templates/` and comes with the image;
  templates in `run/nginx/templates/` still replace it. The container creates
  the `run/` directories it needs and lets Gunicorn write a database and
  media directories it has just created.

### Deprecated

- `BaseService.resolve_entry()`. Providers should yield `Candidate` objects to
  `BaseService.ingest()` instead. The old method still works and emits a
  `DeprecationWarning`. A later release will remove it.

### Removed

- Legacy Sphinx search support.
- The bookmarklet.
- `requirements.txt` and the `workerpool` dependency.
- jQuery and fancyBox. A `user-scripts.js` that uses `$` needs its own copy of
  jQuery. A `PIPELINE` in `settings_local.py` that still lists
  `js/jquery.min.js`, `js/jquery.fancybox.min.js`, `quill/quill.min.js` or the
  fancyBox stylesheet stops `collectstatic` with `glifestream.E001`.

### Fixed

- The share box gives the share sites and Web Share an `https://` link to an
  entry on a site served over HTTPS, instead of an `http://` one that worked
  only through the redirect. Web Share no longer scrolls the page to the top.
- Embedded YouTube videos play again. YouTube's player refuses to play
  (error 153) without a `Referer`, which the pages' `same-origin`
  Referrer-Policy withheld; the player's iframe now sends it the site's origin.
- The fetch status labels, the fetch messages and the year arrows of the
  archive calendar can be translated. The page script's messages are listed in
  one place, and a test checks the list against the script.
- `worker.py --init-files-dirs` no longer fails on a fresh checkout whose media
  directory does not exist yet.
- Re-importing an entry whose thumbnail is already registered no longer breaks
  the surrounding database transaction.
- Ingestion now logs a failed entry save instead of ignoring it.
- Two overlapping imports of one service, such as a WebSub push during a
  scheduled fetch, no longer lose an entry. The import that loses the insert
  race applies its data to the row the other one stored.
- Re-importing an entry no longer logs a database error for every thumbnail it
  already has.
- SQLite transactions run in `IMMEDIATE` mode with a 30 second busy timeout.
  Two transactions that read and then write, such as the worker claiming jobs
  while someone clicks "Run now", could fail one of them immediately with
  "database is locked".
- The fetch worker keeps running when one service's fetch fails. It used to
  re-raise that failure after the batch and exit, relying on a process manager
  to restart it.
- A second fetch worker now refuses to start while one is already running. It
  used to replace the running worker's wake socket and, on every cycle, mark
  that worker's fetches as interrupted and fetch the same services again. The
  worker holds a lock on `<WORKER_SOCKET>.lock` for as long as it runs.
- A failed Bluesky/ATProto fetch now shows up as failed. The provider used to
  swallow every error, from a rejected app password to a network outage, so
  the service status read "Fetch completed" and no retry was scheduled. Its
  client errors are now classified like HTTP errors: rejected credentials and
  unusable payloads wait for the long delay, timeouts, rate limits and server
  errors retry with backoff.
- A Bluesky/ATProto feed containing a post with an image gallery
  (`app.bsky.embed.gallery`) no longer fails to import. The AT Protocol SDK is
  upgraded to 0.0.72, which parses galleries and reads an embed type released
  after it without rejecting the whole feed. A gallery is laid out as a grid
  of square thumbnails, while photos attached as an image embed keep their
  row.
- A Mastodon or PixelFed fetch that gets a non-JSON response no longer records
  the service as checked.
- Resharing a post now registers its local thumbnails. The reshare used to
  register them before it saved the entry, so every registration failed and
  logged an error.
- Favoriting or resharing an entry with several remote images now stores a
  local copy of each. Only the last image in the entry used to be stored.
- `--thumbs-delete-orphans` no longer deletes a thumbnail that an import has
  just downloaded but not yet saved an entry for. Thumbnails newer than a day
  are left for the next run.
- `--thumbs-delete-orphans` no longer stops at a file that disappears while it
  runs, and it deletes a thumbnail from the directory it was found in rather
  than from the one its name implies.
- Saving a token in "configure access" signs the service in without saving
  the service form as well.
- Saving the service form no longer resets "Display entries" when the form
  does not offer it.
- The hints of the service form show whole instead of cut off by their row,
  and the "Public" hint says what unchecking it does. The service's delete
  link looks like the list's red Delete button.
- The cached feeds and pages follow what changes. A saved, hidden or deleted
  entry, service, list or preference empties the page cache, and browsers no
  longer keep their own copy for ten minutes.
- Saving a service works behind a proxy that ends TLS. The form posted to an
  `http://` URL, which the browser sent without the CSRF cookie.
- "Configure access" works for a service not saved yet: it saves the service
  first. A token, once saved, fetches the service right away.
- Numerous regressions in feed output, selfposts parsing, media permissions, and
  datetime handling (naive model datetimes are now normalized to UTC).
- A post by e-mail shows its text in the charset the message declares. It was
  posted as the repr of its bytes, such as `b'Za\xc5\xbc...'`. A post that
  cannot be saved exits with status 70, so the sender gets a bounce.

### Security

- Added CSRF protection across the application.
- Added outbound fetch guardrails to limit server-side request forgery risk.
- `worker.py --email2post` posts only a message that carries
  `EMAIL2POST_SECRET`, as a word of its subject or as the local part or
  `+detail` of a recipient address. It posts nothing until the secret is set.
  The `From` check, `EMAIL2POST_FROM` and `EMAIL2POST_CHECK`, is gone.
  Attachments are kept only for the types in `EMAIL2POST_ATTACHMENT_TYPES`.
  By default those are common images, audio, video, PDF and plain text; SVG,
  HTML and archives are dropped. See "Receive Postings via E-mail" in
  `INSTALL.md`.
- Regular dependency upgrades for `cryptography`, `urllib3`, `requests`, and
  `pyjwt`.

## [1.4] - 2021-03-30

### Added

- SCSS-based stylesheets.
- Fancybox v3 and jQuery 2.

### Changed

- Replaced the TinyMCE editor with Quill.
- Improved audio playback.

### Removed

- Facebook support.
- OpenID support.
- Obsolete service integrations and URL expanders.

## [1.3] - 2021-03-24

Ten years of incremental work between 2011 and 2021.

### Added

- Instagram support and Instagram URL expansion.
- Twitter entities support (photos).
- Python 3 compatibility via Six.
- Pillow-based image handling.
- CSS for mobile devices.
- `rel=canonical` links and the `STREAM_TITLE_SUFFIX` setting.
- hAtom author markup and conditional meta descriptions.
- Fancybox lightbox support.

### Changed

- Upgraded the codebase across Django 1.5, 1.7 and 1.11.
- Reorganized the project folder layout.
- Updated the Twitter API to v1.1 and the YouTube API to v3.
- Switched to the `requests` and `requests-oauthlib` libraries.
- Migrated search to SphinxQL.
- Moved to the `staticfiles` app with django-pipeline, and upgraded TinyMCE
  to 4.x.
- Applied PEP 8 formatting across the codebase.

### Removed

- Google Buzz support.
- The built-in translation feature.

### Fixed

- YouTube and Vimeo playback and feed handling.

## [1.2] - 2011-01-06

### Added

- Inline entry content editing with a TinyMCE editor.
- HTML5 placeholder support in forms.
- CSS sprites for the sharing icons.

### Changed

- Switched to Django 1.2+.
- Updated jQuery to 1.4.4 and started using larger YouTube thumbnails.
- Added `t.co` URL expansion.

## [1.0] - 2010-08-14

First tagged release.

### Added

- Core lifestream aggregation: a `Service`/`Entry`/`Media` data model joining
  external feeds and local `selfposts` into a single stream, with public and
  private (friends-only) visibility.
- Service integrations for RSS/Atom feeds, Twitter, Flickr, YouTube, Vimeo,
  Facebook and Google Buzz.
- Output as HTML, Atom and JSON (with JSONP), plus MediaRSS.
- Full-text search via Sphinx, with a simpler database-backed fallback.
- PubSubHubbub (push) support and feed autodiscovery.
- OAuth client support, OpenID login, and Facebook Connect for friends-only
  posts.
- Custom lists, draft posts, archive browsing and a "Continuous reading" mode.
- File uploads, image scaling and thumbnailing, and extensible oEmbed-based
  embeds.
- URL expansion filters for the common link shorteners and media hosts of the
  era.
- Posting by e-mail.
- OPML import/export.
- A user-facing settings page and the `worker.py` background task runner.
- Internationalization support.
