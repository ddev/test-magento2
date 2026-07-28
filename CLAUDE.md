# CLAUDE.md

Guidance for a future Claude session asked to update this repo again.

## What this repo is

A DDEV-managed Magento 2 install whose sole purpose is to be tarred up and
released as a fixture for `ddev/ddev`'s own test suite
(`pkg/ddevapp/ddevapp_test.go`, the `testpkgmagento2` case, currently around
line 149). That test downloads a tagged GitHub release of this repo's three
`.tarballs/*` and expects, in a fresh ddev magento2 project built from them:

- `/junk.txt` → body `This is a junk`
- `/index.php/unicycle.html` → body contains `unicycle`
- `/media/catalog/product/u/n/unicycle.jpg` → the product image, 200 OK

Do not rename the product SKU/URL key away from `unicycle` or drop
`pub/junk.txt` — those are load-bearing for that test, not incidental.

The full step-by-step recreate procedure lives in `README.md` — keep it
current; this file is about judgment calls and pitfalls, not the mechanical
steps.

## Cross-repo dependency

Cutting a new release here does nothing for `ddev/ddev` until its test file
is updated to point at the new tag (`SourceURL`, `DBTarURL`,
`FilesTarballURL` for the `testpkgmagento2` case). That's a separate PR in a
separate repo — don't assume it's this repo's job unless asked. (As of this
writing, the user said they'd handle that update themselves.)

## Non-obvious things learned doing this in 2026 (Magento 2.4.6-p4 → 2.4.9)

- **`ddev composer create-project` requires an almost-empty project root.**
  It hardcodes a skip-list of directories it tolerates:
  `.claude .ddev .devcontainer .DS_Store .git .idea .tarballs .vscode`
  (see `cmd/ddev/cmd/composer-create-project.go` in `ddev/ddev`,
  `checkForComposerCreateAllowedPaths`). Everything else at the root —
  including plain files like `README.md` and `.gitignore` — must be absent
  or it aborts with `'X' is not allowed to be present`. Move them aside
  before running create-project, restore them after. This list can change
  between ddev versions; if create-project fails with that error, diff
  `git status` against the message's allowed-paths list rather than assuming
  the old dance still works verbatim.
- **Don't pass a subdirectory name to `ddev composer create-project`.**
  Current ddev rejects it outright ("Installing the project in the 'X'
  subdirectory is unsupported") and tells you to use `.` instead. Older
  docs/examples on the web still show a directory argument — ignore them.
- **The absolute-path symlinks in `pub/static` are genuine, version-spanning
  Magento behavior, not a bug in this repo's tar command.** Magento's
  Developer-mode static asset publisher lazily materializes unprocessed
  static view files (vendor JS libs etc.) as symlinks pointing at an
  *absolute* path under Magento's base path (`/var/www/html` in any ddev
  container) the first time each asset is requested — e.g. loading the admin
  login page is enough to trigger a few. `bin/magento
  setup:static-content:deploy` does NOT reproduce this; it always copies. I
  reproduced it fresh on 2.4.9 by clearing `pub/static` and just hitting the
  admin login page, confirming it's not an artifact of the old creation
  script or a version-specific regression. Fix: exclude `pub/static` from
  the code tarball entirely, same as `pub/media`/`var`/`generated` — it's a
  regenerable build artifact, and Magento rebuilds it on first request
  regardless.
- **Elasticsearch is gone; use OpenSearch.** Magento 2.4.9 requires
  OpenSearch (Elasticsearch support was dropped in the 2.4.x line a while
  back). Remove `.ddev/elasticsearch`,
  `.ddev/docker-compose.elasticsearch.yaml`,
  `.ddev/addon-metadata/elasticsearch`, and add the `ddev/ddev-opensearch`
  add-on instead. `ddev magento setup:install` then takes
  `--search-engine=opensearch --opensearch-host=opensearch
  --opensearch-port=9200`.
- **Check current PHP/DB/search versions before hardcoding them.** They
  drift with every Magento release; check
  <https://experienceleague.adobe.com/en/docs/commerce-operations/installation-guide/system-requirements>
  rather than trusting whatever's in this file historically. At the time of
  this update: PHP 8.4 (8.5 supported too, but 8.4 is what Adobe recommends
  for production), MariaDB 12.3, OpenSearch 3.
- **No browser access in this environment** — the product was created via
  the Magento REST API (`/rest/V1/integration/admin/token` for an admin
  token, then `POST /rest/V1/products`, then `POST
  /rest/V1/products/{sku}/media` with a base64-encoded image) rather than by
  clicking through the admin UI as the README literally describes. This
  produces an equivalent result (same DB rows, same generated files under
  `pub/media`) and is more reliably repeatable — prefer it over trying to
  drive a browser, unless a real browser tool is available.
- Old tarball naming had a bug: the "files" tarball's filename hardcoded a
  stale version string (`magento2.4.6-p4`) instead of using the `$VERSION`
  variable used for the other two tarballs. Fixed in this update — all three
  tarball names now consistently use `$VERSION`.
