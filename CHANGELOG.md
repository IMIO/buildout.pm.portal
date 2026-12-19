# Changelog

## Unreleased

### buildout.pm.portal

- DELIBE-344: Use imio.omnia.core 2.0, imio.omnia.tinymce 2.0 and
  imio.omnia.assistant 2.0.0. Anonymous pages no longer show the TinyMCE
  Omnia config (proxy URL and CSRF token).
  [aduchene]
- Use zc.buildout 6.1.0, the version of Plone 6.2.4, in ``requirements.txt``,
  ``versions.cfg`` and ``docker/Dockerfile``. Keep setuptools 81.0.0:
  setuptools 84.2.1 has no ``pkg_resources``, and some add-ons import it when
  the instance starts. Remove the ``zc.recipe.egg`` pin: the Zope 6.4 versions
  give ``zc.recipe.egg`` 6.0.0 and ``zc.recipe.testrunner`` 5.0. Use
  ``imio.recipe.emailkit`` 1.0.0b7, which loads next to a native ``imio``
  namespace.
  [aduchene]
- ``make bootstrap`` creates the virtualenv without a ``.gitignore``. Since
  Python 3.13, ``venv`` writes a ``.gitignore`` that ignores all files, and it
  replaces the ``.gitignore`` of the repository.
  [aduchene]
- Use ``imio.secretfield==1.0.0a2``, the add-on that provides the secret
  field of ``plonemeeting.portal.core``, and follow its releases with bldr.
  [aduchene]

## Release 2.7.6

**Date:** 2026-12-15


### buildout.pm.portal

- DELIBE-360: Upgrade to Plone 6.2.4 for the Plone Security Hotfix
  20261215. Use the ``plone-base:6.2.4`` Docker base image.
  [aduchene]

## Release 2.7.5

**Date:** 2026-11-20


### plonemeeting.portal.core (2.6.2 → 2.6.3)

#### Version 2.6.3 (2026-11-20)

- DELIBE-353: Show the PDF of a publication with the ``pat-pdf-viewer``
  pattern of the new ``imio.pdfviewer`` add-on, in place of the
  ``x-pdf-viewer`` element. The viewer has a text layer and clickable links,
  continuous scroll, fit to width or page, touch gestures and a real full
  screen, and loads pdf.js from the site. The upgrade step to 2602 installs
  the add-on.
  [aduchene]
- DELIBE-351: Move the homepage map to the new ``imio.map.wallonia`` add-on,
  as the ``pat-wallonia-map`` pattern. The homepage uses it in place of the
  ``x-institution-map`` element and gives it one link for each published
  institution. The upgrade step to 2601 installs the add-on.
  [aduchene]
- DELIBE-352: Remove the ``institution-locations`` view and the municipality
  locations it stored on the portal. The map data now ships with
  ``imio.map.wallonia``. The upgrade step to 2601 removes the stored data.
  [aduchene]

### plonetheme.deliberations (1.10 → 1.11)

#### Version 1.11 (2026-11-20)

- DELIBE-353: Give the PDF viewer of ``imio.pdfviewer`` the Délibérations
  colors with its custom properties, in light and dark mode, and keep its
  toolbar under the Plone toolbar. The rules for the old viewer go, with
  the dark mode rules for ``.btn`` and ``.border-end`` that applied to the
  whole site.
  [aduchene]

### buildout.pm.portal

- DELIBE-347: Use plone.namedfile 8.1.2 so that a file range request stops at
  the end of the range. This removes the waitress "application-written content
  exceeded the number of bytes specified by Content-Length header" warnings.
  [aduchene]
- Use ``collective.timedevents==2.0.0`` in ``dev.cfg``. The
  ``collective.autopublishing`` checkout now requires this version, so the
  buildout of the packages that extend ``dev.cfg`` failed. ``versions.cfg``
  keeps 1.1 for the released ``collective.autopublishing``.
  [aduchene]
- DELIBE-351: Use ``imio.map.wallonia==1.0.0a1``, the add-on that provides
  the homepage map of ``plonemeeting.portal.core``, and follow its releases
  with bldr.
  [aduchene]
- DELIBE-353: Use ``imio.pdfviewer==1.0.1``, the add-on that provides the PDF
  viewer of ``plonemeeting.portal.core``, and follow its releases with bldr.
  Use ``imio.map.wallonia==1.0.0a2``: the two add-ons share one React, and
  with 1.0.0a1 the PDF viewer stops with React error #527.
  [aduchene]

## Release 2.7.4

**Date:** 2026-11-16


### plonemeeting.portal.core (2.6.1 → 2.6.2)

#### Version 2.6.2 (2026-11-16)

- DELIBE-333: Refuse a meeting import or synchronization when another one is
  running for the same institution, and send the import and synchronization
  forms only one time.
  [aduchene]
- DELIBE-328: Show the buildout release version in the footer instead of the
  plonemeeting.portal.core version. The footer reads the version and the build
  number from one ``.version`` file (``version=...`` and ``build=...`` lines)
  in the instance working directory. It no longer reads ``.build_number``.
  When the file is not there, it shows the plonemeeting.portal.core version
  and no build number.
  [aduchene]
- DELIBE-343: Let Managers edit the date of a meeting. The ``date_time`` field
  used a permission title in place of a permission id, so the edit form hid it
  from everyone.
  [aduchene]

### buildout.pm.portal

- DELIBE-350: Add `scripts/clean_orphan_rids.py` to find and remove the orphan
  rids of the `portal_catalog`.
  [aduchene]
- DELIBE-345: Raise the ``curl`` timeout of ``docker/tick.sh`` from 10 s to
  300 s, so a slow ``@@tick_fifteen`` is no longer logged as failed. Use
  ``--fail-with-body``, so an HTTP error is logged as a failure with its
  response body.
  [aduchene]
- Use ``imio.recipe.emailkit==1.0.0b6``. With ``zc.buildout`` 6, version
  1.0.0b5 of this recipe does not load when a develop egg declares the
  ``imio`` namespace in the ``pkg_resources`` style
  (``No module named 'imio.recipe'``), so the CI of the packages that extend
  ``dev.cfg`` fails.
  [aduchene]
- DELIBE-328: The Docker image build writes one ``/plone/.version`` file
  with ``version=`` and ``build=`` lines. It replaces ``.build_number``. A
  new ``version`` build argument gives the version: the GitHub workflows
  pass the tag for a release image (``2.7.3``), else the branch name. The
  ``docker-image`` make target passes ``$(VERSION)``. The footer of
  plonemeeting.portal.core reads this file to show the version and the
  build number.
  [aduchene]
- Use ``zc.buildout==5.2.0`` again in ``versions.cfg``, ``requirements.txt``
  and ``docker/Dockerfile``. zc.buildout 6.0.2 processes the ``-nspkg.pth``
  files of develop eggs, so a recipe does not load when it shares a
  namespace with a develop egg that declares this namespace in the
  ``pkg_resources`` style: ``collective.recipe.omelette`` fails with
  ``No module named 'collective.recipe'``, and the CI of the packages that
  extend ``dev.cfg`` fails.
  [aduchene]

## Release 2.7.3

**Date:** 2026-11-16


### buildout.pm.portal

- Upgrade to Plone 6.2.3 (https://dist.plone.org/release/6.2.3) for the
  Plone security fix of 2026-11-10 (remote code execution). It also uses
  ``plone.restapi==10.2.1`` and ``plone.staticresources==3.0.10``, with the
  TinyMCE 8.9.3 security fix. The ``harbor.imio.be/common/plone-base`` base
  image in ``docker/Dockerfile`` moves to 6.2.3.
  [aduchene]
- Use ``pip==26.3`` and ``zc.buildout==6.0.2`` in ``versions.cfg`` and
  ``requirements.txt``, as Plone 6.2.3 does. Keep ``setuptools==81.0.0``
  (Plone 6.2.3 uses 84.2.1): setuptools 82 and later do not ship
  ``pkg_resources``, and add-ons (``imio.helpers``, ``appy``,
  ``collective.documentgenerator``, ``collective.exportimport``,
  ``collective.fingerpointing``, ``collective.timedevents``,
  ``eea.facetednavigation``) still import it at runtime.
  [aduchene]

## Release 2.7.2

**Date:** 2026-11-04


### plonemeeting.portal.core (2.6.0 → 2.6.1)

#### Version 2.6.1 (2026-11-04)

- DELIBE-309: Support Plone 6.2 on Python 3.12 to 3.14, and run the tests
  against Plone 6.2.
  [aduchene]
- DELIBE-309: Fix the "Settings" tab marked as current on every institution
  page with Plone 6.2.
  [aduchene]
- DELIBE-309: Keep ``logo_raster.png`` when the frontend bundle is built.
  [aduchene]
- DELIBE-320: Bust the cache of the institution custom colors CSS when an
  institution is added or modified.
  [aduchene]
- Set the institution authentication method after the migration of its users
  to SSO: ``oidc`` when no local account remains, else a new ``both`` value
  that sends the login link to ``@@login-choice``.
  [aduchene]
- DELIBE-341: Reserve the institution "Authentication" fieldset to Zope
  admins. Institution managers could see and edit it.
  [aduchene]

### imio.omnia.core (1.1 → 1.3)

#### Version 1.3 (2026-10-09)

- Breaking: replace the custom HMAC Bearer token of ``@@omnia-openai-api`` by
  plone.protect's CSRF token (``X-CSRF-TOKEN`` header) and remove
  ``imio.omnia.core.tokens``.
  [chris-adam]

#### Version 1.2 (2026-08-11)

- Set `Plone` as the default `SITE_ID` when not defined.
  [boulch]

### imio.omnia.assistant (1.0 → 1.1)

#### Version 1.1 (2026-10-09)

- Bump @imiobe/omnia-assistant-ui from 0.3.2 to 2.9.0 and replace the HMAC
  token by Plone's CSRF token (``X-CSRF-TOKEN`` header).
  [chris-adam]
- Replace the ``mode`` setting by ``layout`` (``floating`` / ``sidebar``),
  migrated by upgrade step 1003.
  [chris-adam]
- Require imio.omnia.core 1.3: its proxy checks the CSRF token the widget
  sends.
  [duchenean]

## Release 2.7.1

**Date:** 2026-10-23


### buildout.pm.portal

- Upgrade to Plone 6.2.2.1 (https://dist.plone.org/release/6.2.2.1) for the
  Plone security fixes of 2026-10-22. It uses ``plone.app.content==5.0.1``,
  which fixes an information disclosure (GHSA-vhwp-qc29-j4xp, CVSS 5.3):
  anonymous users could list the ids and names of the users and groups of
  the site through the REST API. It also uses ``certifi==2026.10.19`` and
  ``Pillow==13.0.0``. The ``harbor.imio.be/common/plone-base`` base image in
  ``docker/Dockerfile`` moves to 6.2.2.1, which has updated
  ``ca-certificates``.
  [aduchene]
- Use ``pip==26.2.2`` in ``versions.cfg`` and ``requirements.txt``, as
  Plone 6.2.2.1 does.
  [aduchene]

## Release 2.7.0

**Date:** 2026-09-29


### buildout.pm.portal

- DELIBE-309: Upgrade to Plone 6.2.2 (https://dist.plone.org/release/6.2.2):
  extend its ``versions.cfg``/``versions-extra.cfg`` in ``prod.cfg`` and
  ``plone-6.2.x.cfg`` in ``dev.cfg``. The ``harbor.imio.be/common/plone-base``
  base image in ``docker/Dockerfile`` moves to 6.2.2, which runs Ubuntu 26.04
  and Python 3.14: install ``python3-venv``, ``libmemcached11t64`` and
  ``libxml2-16``, and drop ``libpcre3-dev``. ``make bootstrap`` uses
  ``python3.14``.
  [aduchene]
- DELIBE-309: Align the build tool pins in ``versions.cfg`` and
  ``requirements.txt`` with Plone 6.2.2: ``zc.buildout==5.2.0``,
  ``setuptools==81.0.0``, ``pip==26.2.1``, ``wheel==0.48.0`` and
  ``packaging==26.3``. Drop the overrides older than the Plone 6.2.2 pins
  (``prompt-toolkit``, ``docutils``, ``python-dateutil``, ``anyio``, ``idna``).
  Keep ``natsort==6.2.1``: natsort 8 sorts accented category titles after
  plain ones in the C locale.
  [aduchene]
- DELIBE-309: Use ``imio.recipe.emailkit = 1.0.0b5``, which allows Python 3.14.
  [aduchene]
- DELIBE-309: Add a ``harbor.imio.be/common/libreoffice:26.2`` sidecar to
  ``docker/docker-compose.yml``, set with ``OO_SERVER`` and ``OO_PORT``. The
  UNO client in the image is LibreOffice 26.2 and drops the connection to
  LibreOffice 7.3 and 25.2 servers: upgrade the LibreOffice sidecar to 26.2
  before you deploy this release.
  [aduchene]

## Release 2.6.1

**Date:** 2026-09-29


### plonemeeting.portal.core (2.5.2 → 2.6.0)

#### Version 2.6.0 (2026-09-28)

- Fix the wrong title attributes on buttons on the ``@@manage-institution`` view.
  [aduchene]
- DELIBE-293: Add ``imio.emailkit`` to send styled emails.
  [aduchene]
- DELIBE-293: Send an email to the user when their account moves to SSO.
  [aduchene]
- SUP-55384: The Keycloak sync and the local-to-SSO migration grant the
  ``Member`` role to SSO accounts that have no role.
  [aduchene]

## Release 2.6.0

**Date:** 2026-09-28


### buildout.pm.portal

- DELIBE-293: Add ``imio.emailkit`` to the instance eggs, for styled and
  translated HTML mails. Its ``imio.recipe.emailkit`` recipe is wired as the
  ``emails`` part in ``dev.cfg`` and generates ``bin/compile-emails``,
  ``bin/check-emails`` and ``bin/preview-emails``. Both packages are pinned in
  ``versions.cfg`` and tracked in ``bldr.toml``.
  [aduchene]

### imio.emailkit (new → 1.0.0b3)

#### Version 1.0.0b3 (2026-09-28)

- Release again with no code change. The PyPI simple index did not list
  1.0.0b2.
  [aduchene]

#### Version 1.0.0b2 (2026-09-28)

- Add the ``imio.emailkit:user_migrated_to_sso`` template. It tells a user that
  their local account now logs in through Wallonie Connect, shows their
  former username, and links to the Wallonie Connect documentation.
  [aduchene]
- Stop ``bin/preview-emails`` reporting FAILED for a fixture that an installed
  egg cannot ship. A package with no source tree is now reported as a plain
  fact, as ``@@emailkit-preview`` already does.
  [aduchene]

#### Version 1.0.0b1 (2026-09-14)

- Initial release: ``render()`` and ``render_shell()`` with entry-point template
  discovery, the ``Email`` builder with per-language, transaction-safe
  delivery, the *"Send styled email"* content-rule action, the Manager-only
  ``@@emailkit-preview`` view, the built-in design kit with dark-mode support,
  restyled Plone password-reset and registration mails, and FR/NL/DE catalogs.
  See https://github.com/IMIO/imio.emailkit/blob/main/CHANGELOG.md.
  [aduchene]

## Release 2.5.4

**Date:** 2026-08-28


### plonemeeting.portal.core (2.5.1 → 2.5.2)

#### Version 2.5.2 (2026-08-28)

- DELIBE-331: Make the homepage map tile server URL and attribution
  configurable through two Plone registry records, passed to the
  institutions map component with the previous Carto values kept as
  defaults/fallbacks.
  [aduchene]

## Release 2.5.3

**Date:** 2026-08-26


### plonemeeting.portal.core (2.5.0 → 2.5.1)

#### Version 2.5.1 (2026-08-26)

- DELIBE-297: Add an admin-only page to manually migrate a user account onto
  another one, for accounts whose email does not match their SSO identity.
  [aduchene]

## Release 2.5.2

**Date:** 2026-08-17


### plonemeeting.portal.core (2.4.4 → 2.5.0)

#### Version 2.5.0 (2026-08-17)

- Warn managers viewing an unpublished publication that re-publishing it will
  lose the existing qualified timestamp, and advise recreating it through the
  supersede ("remplacé par") archiving system.
  [DELIBE-317]
- DELIBE-297: Integrate Wallonie Connect (Keycloak) SSO through a new
  ``pas.plugins.oidc`` dependency. A single site-wide ``oidc`` PAS plugin is
  installed and configured from the ``keycloak_*`` environment variables
  (issuer, client id/secret, allowed groups) and stays deactivated while
  unconfigured. Institutions get an "Authentication" fieldset:
  ``authentication`` (Plone / OIDC-Keycloak) and ``sso_realm_id``, which
  scopes the Keycloak admin-API user sync.
  [aduchene]
- DELIBE-297: Unify SSO and local user management in a single "Users
  management" view. Institution members are reconciled with Keycloak on
  every load (with a warning when it is unreachable); provisioned accounts
  are flagged with a new ``account_type`` memberdata property and shown
  with a Local/SSO pill. SSO accounts are read-only (managed by the
  identity provider) and an "Add users" button links to the
  ``keycloak_add_user_url`` form.
  [aduchene]
- DELIBE-297: Route logins by authentication method. The footer's "Log in"
  goes straight to the OIDC flow for Keycloak institutions, and on the
  portal home page to a new ``@@login-choice`` page offering Wallonie
  Connect or a délibérations.be account.
  [aduchene]
- DELIBE-297: Add an admin-only "Migrate users to SSO" action on
  institutions (``@@migrate-institution-users``, also exposed as ``POST
  @migrate-users-to-sso`` on the REST API). After a Keycloak sync, each
  local account whose email matches an SSO account has its group
  memberships, content ownership and Creator reassigned, then is deleted —
  without firing any modified event or touching modification dates, so
  qualified timestamps are preserved.
  [aduchene]

### plonetheme.deliberations (1.9 → 1.10)

#### Version 1.10 (2026-08-17)

- Style the ``@@login-choice`` page: equal-height buttons, a pink
  Wallonie Connect button and a full-width migration notice flush with
  the card edges.
  [aduchene]

## Release 2.5.1

**Date:** 2026-08-03


### imio.omnia.core (1.0 → 1.1)

#### Version 1.1 (2026-08-03)

- Fix an instance startup crash loop: when every mapped environment variable
  already matched the registry, ``sync_env_to_registry`` left the connection
  joined to a transaction (silencing the fingerpointing audit log writes to
  the registry unconditionally) and ``ConnectionStateError`` aborted Zope
  startup.
  [duchenean]

## Release 2.5.0

**Date:** 2026-08-03


- Upgrade to Plone 6.1.5 (https://dist.plone.org/release/6.1.5): bump the
  ``versions.cfg``/``versions-extra.cfg`` extends in ``prod.cfg`` and the
  ``harbor.imio.be/common/plone-base`` base image plus ``PLONE_VERSION`` in
  ``docker/Dockerfile``. ``dev.cfg`` needed no change since it already tracks
  ``6.1-latest``.
  [aduchene]
- Drop the now-redundant security overrides from ``versions.cfg``: Plone 6.1.5
  ships the exact same versions, so ``plone.restapi==9.15.6``,
  ``plone.app.textfield==3.0.2`` (CVE-2026-54503) and
  ``plone.app.portlets==6.0.4``, ``plone.app.event==5.2.4``,
  ``plone.app.dexterity==4.1.3``, ``plone.app.contenttypes==4.0.10``,
  ``RestrictedPython==8.3`` (security fixes 2026-06-23) are no longer pinned
  locally.
  [aduchene]
- Follow the ``imio.omnia.core`` 1.0 ``httpx`` → ``httpx2`` migration in
  ``versions.cfg``: drop the ``httpx==0.28.1`` pin and pin ``httpx2==2.9.1``,
  ``httpcore2==2.9.1``, ``truststore==0.10.4`` plus the new ``authlib==1.7.2``
  and its ``joserfc==1.7.4`` dependency. Also override ``idna`` to 3.18, since
  ``httpx2`` requires ``idna>=3.18`` while the Zope 5.14.2 version set
  (inherited via Plone 6.1.5) pins it to 3.11.
  [aduchene]

### imio.omnia.core (1.0a2 → 1.0)

#### Version 1.0 (2026-08-03)

- DELIBE-289: Add configurable API timeout.
  [duchenean]
- OIA-241: Authenticate outbound Omnia API calls with Keycloak SSO-Apps
  OAuth 2.0 (ROPC / client credentials via authlib), configurable in the
  control panel, with credentials supplied by the cross-application
  ``SSO_APPS_*`` environment variables. OAuth 2.0 is the default scheme for
  both the Omnia Core API and the OpenAI gateway.
  [duchenean]
- DELIBE-322: Replace ``httpx`` with ``httpx2`` (maintained pydantic fork).
  [duchenean]
- Removed the unused Vite/React scaffold from ``browser/resources``.
  [duchenean]

### imio.omnia.tinymce (1.0a4 → 1.0)

#### Version 1.0 (2026-08-03)

- Build the JS bundle from the published `@imiobe/omnia-tinymce` npm package (pinned to 0.3.0) instead of the git submodule sources.
  [thomlamb]

### imio.omnia.assistant (1.0a4 → 1.0)

#### Version 1.0 (2026-08-03)

- OIA-241: Follow imio.omnia.core's httpx -> httpx2 migration in test mocks;
  drop unused httpx dependency.
  [duchenean]

- OIA-241: Bundle the UI from the published npm package
  @imiobe/omnia-assistant-ui (0.3.2) instead of a git submodule.
  [duchenean]

## Release 2.4.15

**Date:** 2026-07-09


### plonemeeting.portal.core (2.4.3 → 2.4.4)

#### Version 2.4.4 (2026-07-09)

- DELIBE-318: Store the ``meeting_type`` on each meeting instead of reading it
  from the institution. The value is copied from the institution at import time,
  views read it from the meeting (falling back to the institution), and an
  upgrade step backfills existing meetings. First step toward decoupling the
  iA.Délib configuration.
  [aduchene]
- DELIBE-285: Add a "Duplicate" publication action that opens the add form
  pre-filled from the original (except timestamps and publication dates) and
  sets the new publication to supersede the original.
  [aduchene]
- DELIBE-312: Fix an issue when an anonymous user was trying to access a private decision.
  Add a new comprehensive unit test `test_anonymous_unauthorized_item_view`.
  [aduchene]
- DELIBE-319: Be more defensive in `_fetch_external_data_for_vocabulary`: when a meeting
  config is disabled in iA.Delib, the `extra_include_*` key is missing from the response,
  which raised a `KeyError`. Now log a warning and keep the previously saved values.
  [aduchene]

## Release 2.4.14

**Date:** 2026-06-24


### buildout.pm.portal

- Pin the Plone 6.1 security fixes announced 2026-06-23
  (https://community.plone.org/t/plone-security-fixes-20260623/23085):
  ``plone.app.portlets==6.0.4`` (GHSA-rr49-f9g6-c9r5, GHSA-x5g3-w747-2h8q),
  ``plone.app.event==5.2.4`` (GHSA-r82h-mqw3-fc56),
  ``plone.app.dexterity==4.1.3`` (GHSA-5426-92w4-wvhv),
  ``plone.app.contenttypes==4.0.10`` (GHSA-8pcw-h6w9-h46g) and
  ``RestrictedPython==8.3`` (GHSA-ffg3-p8fm-mjx2).
  [aduchene]

## Release 2.4.13

**Date:** 2026-06-17


### buildout.pm.portal

- Bake the deliberations.be deploy-automation upgrade helpers into the image
  (`scripts/check-pending-upgrades.py`, `scripts/run-upgrades.py`) and remove the
  dead `scripts/run_portal_upgrades.py` (it imported `collective.upgrade`, which
  is not installed in the image). (DELIBE-311)
  [aduchene]

## Release 2.4.12

**Date:** 2026-06-16


### collective.big.bang (1.0.3 → 1.1.0)

#### Version 1.1.0 (2025-10-14)

- Added expansion feature, which allows to perform all pending upgrade steps in one operation.
  [bsuttor]

- Upgrade dev environment to Plone 6.1
  [remdub]

## Release 2.4.11

**Date:** 2026-06-16


### plonetheme.deliberations (1.8 → 1.9)

#### Version 1.9 (2026-06-16)

- On mobile (<768px), pin the fixed PDF viewer toolbar to the top of the
  viewport (``top: 0``) since the navbar is now fixed at the bottom.
  [aduchene]

## Release 2.4.10

**Date:** 2026-06-16


- Pin ``plone.restapi`` to 9.15.6 to address CVE-2026-54503.
  [aduchene]
- Pin ``plone.app.textfield`` to 3.0.2 (Plone 6.1).
  [aduchene]

## Release 2.4.9

**Date:** 2026-06-15


- Docker: register the cron tick idempotently. The entrypoint now overwrites
  the ``imio`` crontab instead of appending to it, so restarting an instance
  (``docker start`` / ``restart: always``) no longer accumulates duplicate
  ``*/15 * * * * /tick.sh`` entries that fire the tick multiple times.
  [aduchene]

## Release 2.4.8

**Date:** 2026-06-15


### plonemeeting.portal.core (2.4.2 → 2.4.3)

#### Version 2.4.3 (2026-06-15)

- Fix typo.
  [aduchene]

## Release 2.4.7

**Date:** 2026-06-15


### plonemeeting.portal.core (2.4.1 → 2.4.2)

#### Version 2.4.2 (2026-06-15)

- Send the ``Last-Modified`` header again on the ``@@custom_colors.css``
  view, so browsers refresh the CSS when an institution changes its colors.
  [DELIBE-306]
  [aduchene]

- Add Plausible web statistics dashboards: a ``@@statistics`` view on each
  institution and a global control panel. The dashboard is shown in an
  iframe; the Plausible site and its shared link are created (or refreshed)
  on each visit, so the dashboard keeps working even if the link is deleted
  or changed on the Plausible side. The Plausible URL, API key and site
  domain are set in the registry, and a clear message is shown when Plausible
  is not reachable. [DELIBE-307]
  [aduchene]

- Add RSS/Atom feeds of the latest decisions and publications. Feeds are
  available on the usual Plone URLs, e.g.
  ``/<institution>/publications/rss.xml``, and list the most recent
  published items first. An upgrade step turns them on for existing
  institutions. [DELIBE-255]
  [aduchene]

- Add a "Remove expiration date" action on publications, for publications
  managers and site administrators. It clears the expiration date while
  keeping the qualified timestamp. Also improve the help text of the
  expiration date field. [DELIBE-305]
  [aduchene]

- Drop support for Python 3.11; require Python >= 3.12 (``python_requires``,
  classifiers and Ruff ``target-version`` updated accordingly).
  [aduchene]

- Adopt Ruff for Python linting/formatting (``pyproject.toml`` ``[tool.ruff]``,
  ``line-length = 120``) and ``zpretty`` for templates/ZCML/XML; drop the old
  ``.flake8`` / ``.isort.cfg`` / ``setup.cfg``. Run on demand via ``make lint``
  (``ruff check``) and ``make format`` (``ruff`` + ``zpretty``) — no pre-commit,
  tox or CI. The codebase is intentionally not reformatted here; run
  ``make format`` to apply it as a dedicated change. [DELIBE-291]
  [aduchene]

- Add a configurable ``website_url`` field on ``Institution`` that keeps a
  published ``Link`` (``website-url``) to the communal website in sync. The
  link is managed from the add/modify event subscribers
  (``sync_website_link``) instead of a property setter, so it no longer
  crashes when the field is set before the institution is added to the
  portal, and clearing the URL removes the link. [DELIBE-112]
  [aduchene]

- Fix test layer: load ``imio.omnia.core``, ``imio.omnia.assistant`` and
  ``imio.omnia.tinymce`` ZCML in ``testing.py`` so the ``:default`` profile
  dependency chain resolves under the test fixture (``z3c.autoinclude`` is
  disabled there).
  [aduchene]
- Remove dead ``get_api_url_for_meeting_item`` (singular) helper from
  ``utils.py`` — orphaned since 2021 with no callers.
  [aduchene]
- Tighten ``.coveragerc`` ``include`` pattern so it matches regardless of
  the cwd from which coverage is invoked.
  [aduchene]
- Add tests for ``PreSyncReportForm._reconcile_items`` /
  ``_reconcile_annexes``, ``ImportMeetingForm`` / ``PreSyncReportForm`` /
  ``PreImportReportForm`` button handlers, the ``sync_meeting``
  orchestrator, ``MeetingAddForm.updateFields``,
  ``MeetingEditForm.handleApply`` / ``handleCancel``, the
  ``validate_no_already_superseded`` schema validator and
  ``SupersedeAdapter.supersedes_items`` / ``has_supersedes_items``, plus
  ``get_api_url_for_presync_meeting_items``. Suite goes 182 → 204 tests;
  application-code coverage 87% → 94%.
  [aduchene]

### plonetheme.deliberations (1.7 → 1.8)

#### Version 1.8 (2026-06-15)

- Style the ``website-url`` navigation item (return link to the
  institution's own website): pushed to the far right on desktop and
  flagged with an outbound-link icon. [DELIBE-112]
  [aduchene]
- Brand the edit toolbar: iMio header with the institution logo (linking
  to the site root) and the navigation-root title (linking to the
  navigation root).
  [aduchene]
- On mobile and tablet (<992px), replace the cramped collapsed toolbar
  with a floating action button that slides the toolbar in as an
  off-canvas left icon-rail.
  [aduchene]
- Host the toolbar template override
  (``plone.app.layout.viewlets.toolbar``) in the theme instead of
  plonemeeting.portal.core.
  [aduchene]
- Give the ``#portal-globalnav`` a top gradient border matching the
  footer.
  [aduchene]
- Style the "Flux RSS" document action as a centered pill button using
  the institution colour.
  [aduchene]
- On mobile and tablet (<992px), replace the offcanvas hamburger menu
  with a fixed bottom tab bar (a Preact component built from the global
  navigation): up to three primary section tabs plus a "Plus" overflow
  popover, the active tab using the per-institution accent colour.
  [aduchene]
- Compact the mobile/tablet header: cap the institution logo height and
  trim the surrounding padding so page content is no longer pushed
  below the fold.
  [aduchene]
- Align the Plausible statistics dashboard (``@@statistics`` /
  ``@@plausible-statistics``) with the site's content container: oversize
  the embed iframe by the dashboard's internal side padding (the
  dashboard's own max-width is lifted through Plausible's embed styles
  injection, see plonemeeting.portal.core). [DELIBE-307]
  [aduchene]

## Release 2.4.1

**Date:** 2026-04-03


### plonemeeting.portal.core (2.4.0 → 2.4.1)

#### Version 2.4.1 (2026-04-03)

- Enable AI assistant on ``Item`` (Decision) content type in addition to ``Publication``.
  [aduchene]

## Release 2.4.0

**Date:** 2026-04-03


### plonemeeting.portal.core (2.3.2 → 2.4.0)

#### Version 2.4.0 (2026-04-03)

- Integrate ``imio.omnia.core``, ``imio.omnia.assistant`` and ``imio.omnia.tinymce`` as dependencies.
  [aduchene]
- Add ``enable_ai_assistant`` and ``ai_assistant_system_prompt`` fields to ``Institution`` (new AI fieldset).
  [aduchene]
- Implement ``AssistantAdapter``: assistant only available on ``Publication`` content type
  when ``enable_ai_assistant`` is enabled on the institution.
  [aduchene]
- Implement ``OrganizationIDProvider``: resolves the organization ID from the institution
  containing the current publication.
  [aduchene]
- Grant ``Anonymous`` role access to ``@@omnia-assistant-api`` so the assistant works
  on public publication pages.
  [aduchene]
- Add upgrade step to 2400: installs the three omnia add-ons and re-imports ``typeinfo``
  and ``rolemap``.
  [aduchene]

## Release 2.3.3

**Date:** 2026-01-28


### plonemeeting.portal.core (2.3.1 → 2.3.2)

#### Version 2.3.2 (2026-01-28)

- DELIBE-152: Improve i18n translations.
  [aduchene]

### plonetheme.deliberations (1.6 → 1.7)

#### Version 1.7 (2026-01-28)

- Minor changes regarding some z-index issues.
  [aduchene]

## Release 2.3.2

**Date:** 2026-01-19


### imio.webspellchecker (1.0b7 → 1.2)

#### Version 1.2 (2026-01-19)

- Use defer `<script>`'s attribute so it doesn't block the whole page in case the service isn't responding.
  [aduchene]

#### Version 1.1 (2025-07-11)

- Fixed installation by renaming the `base` profile to `install-base` so it is
  no more alphabetically before `default`.
  Removed `metadata.xml` from the `install-base` profile.
  [gbastien, aduchene]

## Release 2.3.1

**Date:** 2025-12-10


### plonemeeting.portal.core (2.3.0 → 2.3.1)

#### Version 2.3.1 (2025-12-10)

- Fix `publication_workflow` perms and guards.
  [aduchene]
- Fix upgrade step to 2300.
  [aduchene]

### plonetheme.deliberations (1.5 → 1.6)

#### Version 1.6 (2025-12-10)

- Minor tweaks.
  [aduchene]

## Release 2.3.0

**Date:** 2025-12-09


### plonemeeting.portal.core (2.2.6 → 2.3.0)

#### Version 2.3.0 (2025-12-09)

- DELIBE-256: Patch `Products.CMFPlone.resources.utils.get_resource` to disable useless verbose logger
  when getting a resource.
  [aduchene]
- DELIBE-152: Add new state `archived` to `publication_workflow` and allow institution manager to archive publications.
  [aduchene]
- DELIBE-152: Add 2 new groups `*-publications-creators` and `*-publications-reviewer`
  for each institution to manage publication creation and review.
  [aduchene]
- DELIBE-152: Add new state `proposed` to `publication_workflow` and allow creators to propose publications for review.
  [aduchene]
- DELIBE-152: Add new `Supersede` behavior to `Publication` content type to manage publication versions.
  [aduchene]
- Reorder fiels and fieldsets on `Institution`.
  [aduchene]
- New overridable translations to keep them when updating the translations to ease navigation on the page.
  [aduchene]
- Begin implementation of a generic table of contents for publications.
  [aduchene]
- Refactor how review_state is displayed and translated across the package.
  [aduchene]
- Refactor forms to use the same `BaseAddForm` and `BaseEditForm` for content types.
  Allowing to sort fieldsets and to hide some fieldsets to non plone site administrators.
  [aduchene]
- Add 2 configurable default texts on `Institution` to be used on when a new publication is created:
  `default_publication_consultation_text`, `default_publication_text`.
  [aduchene]
- Add new field `archived_publication_warning_text` on `Institution` to display
  a warning message on archived publications.
  [aduchene]
- Add a configurable default text on `Institution` to be used on when a new meeting is imported:
  `default_meeting_custom_info`.
  [aduchene]
- DELIBE-58: Order global categories on faceted views too.
  [aduchene]
- Add a base `PlonemeetingMigrator` class to ease future migrations.
  [aduchene]
- Improve login page.
  [aduchene]

### plonetheme.deliberations (1.4 → 1.5)

#### Version 1.5 (2025-12-09)

- Theming for login page, publication timeline, publication related items.
  [aduchene]

## Release 2.2.7

**Date:** 2026-01-19


### imio.webspellchecker (1.0b7 → 1.2)

#### Version 1.2 (2026-01-19)

- Use defer `<script>`'s attribute so it doesn't block the whole page in case the service isn't responding.
  [aduchene]

#### Version 1.1 (2025-07-11)

- Fixed installation by renaming the `base` profile to `install-base` so it is
  no more alphabetically before `default`.
  Removed `metadata.xml` from the `install-base` profile.
  [gbastien, aduchene]

## Release 2.2.6

**Date:** 2025-12-11


### plonemeeting.portal.core (2.2.5 → 2.2.6)

#### Version 2.2.6 (2025-12-11)

- Sort publications on effective date and sortable_title on faceted view.
  [aduchene]

## Release 2.2.5

**Date:** 2025-10-24


### plonemeeting.portal.core (2.2.4 → 2.2.5)

#### Version 2.2.5 (2025-10-24)

- Remove `x-twitter` in `site_socials` actions.
  [aduchene]
- SUP-48246: Human sort `global_categories` and `document_types` vocabularies.
  [aduchene]
- Add a new values for `document_types` vocabulary.
  [aduchene]

## Release 2.2.4

**Date:** 2025-10-21


### plonemeeting.portal.core (2.2.3 → 2.2.4)

#### Version 2.2.4 (2025-10-21)

- Inherit of `DXDocumentGenerationHelperView` instead of `DocumentGenerationHelperView`
  in `docgen.PMDocumentGenerationHelperView`.
  [aduchene]

## Release 2.2.3

**Date:** 2025-09-12


### plonemeeting.portal.core (2.2.2 → 2.2.3)

#### Version 2.2.3 (2025-09-12)

- Fix an issue with `get_contentbrowser_options`.
  [aduchene]

## Release 2.2.2

**Date:** 2025-09-12


### plonemeeting.portal.core (2.2.1 → 2.2.2)

#### Version 2.2.2 (2025-09-12)

- Fix an issue in `InstitutionTemplatesVocabularyFactory`.
  [aduchene]
- Fix an issue in `event.check_publication_timestamp`.
  [aduchene]

## Release 2.2.1

**Date:** 2025-09-10


### plonemeeting.portal.core (2.1.12 → 2.2.1)

#### Version 2.2.1 (2025-09-10)

- Integrate collective.documentgenerator to generate a documents from content types.
  [aduchene]
- Add default templates for `Publication` to be used by collective.documentgenerator.
  [aduchene]
- Add missing plone.icons to content types.
  [aduchene]

#### Version 2.2.0 (2025-09-08)

- DELIBE-251: New timestamping format (ASiC) for publications, combining the archive and the timestamp in a single file.
  [aduchene]
- DELIBE-228: Add a new JS form to validate the new publication timestamping format.
  [aduchene]
- Adapt `publication.pt` to include new timestamping format.
  [aduchene]

### plonetheme.deliberations (1.3 → 1.4)

#### Version 1.4 (2025-09-08)

- Re-release.
  [aduchene]

### collective.timestamp (1.3 → 1.5)

#### Version 1.5 (2025-09-10)

- Properly translate labels in `TimestampInfo`.
  [aduchene]

#### Version 1.4 (2025-08-26)

- Add a new view `TimestampInfo` to have more info about the timestamp that can also be used as an util view.
  [aduchene]

## Release 2.1.13

**Date:** 2025-07-01


### plonemeeting.portal.core (2.1.11 → 2.1.12)

#### Version 2.1.12 (2025-07-01)

- DELIBE-245: timestamp invalidation overhaul.
  [aduchene]
- Change the map center offset to be more centered on the institution.
  [aduchene]
- Make the PDF Viewer displaying pages in full width by default.
  [aduchene]
- Remove the the `get_resource` patch.
  [aduchene]
- DELIBE-249: Allow to directly publish a publication in private state with an effective date.
  [aduchene]

## Release 2.1.12

**Date:** 2025-06-23


### collective.timestamp (1.2 → 1.3)

#### Version 1.3 (2025-06-23)

- Avoid modifying list passed as argument in `utils.timestamp`.
  [aduchene]

## Release 2.1.10

**Date:** 2025-06-19


### plonemeeting.portal.core (2.1.10 → 2.1.11)

#### Version 2.1.11 (2025-06-19)

- Fix an issue with `publication.EditForm`.
  [aduchene]

## Release 2.1.9

**Date:** 2025-06-19


### plonemeeting.portal.core (2.1.9 → 2.1.10)

#### Version 2.1.10 (2025-06-19)

- Prevent Editor to edit a publication in planned state.
  [aduchene]
- Move table_of_contents field to the general fieldset.
  [aduchene]
- Prevent and show an error message when a publication effective date is removed in planned state.
  [aduchene]
- Add missing translations.
  [aduchene]

### collective.timestamp (1.0a2 → 1.2)

#### Version 1.2 (2025-06-19)

- Fixed a bug with `utils.timestamp` stuck in an infinite loop when use_failover was False.
  [aduchene]
- Changed default values of `ITimestampingSettings` and set required fields.
  [aduchene]

#### Version 1.1 (2025-06-19)

- Fix a bug with TimeStamper.timestamp not returning the correct value.
  [aduchene]

## Release 2.1.8

**Date:** 2025-06-12


### plonemeeting.portal.core (2.1.7 → 2.1.9)

#### Version 2.1.9 (2025-06-12)

- Fix bad release.
  [aduchene]

#### Version 2.1.8 (2025-06-12)

- Fix wrong permission in `preview_meeting.pt`.
  [aduchene]
- DELIBE-111: Add a warning message to the publication manager if the publication date is in the past.
  [aduchene]
- DELIBE-206: Add `webstats_js` field on Institution and override AnalyticsViewlet to use it.
  [aduchene]
- DELIBE-237: Fix no effective date when timestamping was disabled.
  [aduchene]

## Release 2.1.7

**Date:** 2025-05-19


### plonemeeting.portal.core (2.1.6 → 2.1.7)

#### Version 2.1.7 (2025-05-19)

- DELIBE-224: Fix file upload issue in the rich text editot's content browser.
  [aduchene]

## Release 2.1.6

**Date:** 2025-05-14


### plonemeeting.portal.core (2.1.5 → 2.1.6)

#### Version 2.1.6 (2025-05-14)

- DELIBE-221: Fix an permission issue with the "Add meeting" button in the faceted view.
  [aduchene]
- DELIBE-223: Fix bleeding groups from other institutions in manage-edit-user view.
  [aduchene]
- Add a back button to the File view.
  [aduchene]
- Refactor and extract annexes into macros.
  [aduchene]

### plonetheme.deliberations (1.2 → 1.3)

#### Version 1.3 (2025-09-08)

- Floating buttons in forms.
  [aduchene]
- Theming about timestamping form.
  [aduchene]

## Release 2.1.5

**Date:** 2025-05-12


### plonemeeting.portal.core (2.1.4 → 2.1.5)

#### Version 2.1.5 (2025-05-12)

- DELIBE-222: Fix an issue regarding the last Contentbrowser changes.
  [aduchene]

## Release 2.1.4

**Date:** 2025-05-06


### plonemeeting.portal.core (2.1.2 → 2.1.4)

#### Version 2.1.4 (2025-05-06)

- Change default timestamping service in default profile.
  [aduchene]
- Make sure Contentbrowser is using the navigation root as rootPath.
  [aduchene]

## Release 2.1.3

**Date:** 2025-04-30


### plonemeeting.portal.core (2.1.1 → 2.1.2)

#### Version 2.1.2 (2025-04-30)

- DELIBE-199: Users are now manageable by institution.
  [aduchene]
- DELIBE-199: Add new member and manager groups for each institution.
  [aduchene]
- DELIBE-199: New institution settings navigation tab and view.
  [aduchene]

### plonetheme.deliberations (1.1 → 1.2)

#### Version 1.2 (2025-04-30)

- Manage institution theming.
  [aduchene]

## Release 2.1.1

**Date:** 2025-03-21


### plonemeeting.portal.core (2.1.0 → 2.1.1)

#### Version 2.1.1 (2025-03-21)

- DELIBE-23/DELIBE-206: Complete the upgrade step 2100.
  [aduchene]
- DELIBE-24: Fix an issue where a decisions manager could not remove items from a meeting.
  [aduchene]
- Handle multiple possible cron paths in the Prometheus export view.
  [aduchene]

### plonetheme.deliberations (1.0 → 1.1)

#### Version 1.1 (2025-03-04)

- Misc. fixes and tweaks.
  [aduchene]

## Release 2.1.0

**Date:** 2025-02-28


### plonemeeting.portal.core (2.0.5 → 2.1.0)

#### Version 2.1.0 (2025-02-28)

- DELIBE-196: Plone 6.1 compatibility.
  [aduchene]
- DELIBE-23/DELIBE-206: Uninstall collective.cookiecuttr.
  [aduchene]

#### Version 2.0.6 (unreleased)

- DELIBE-186: Add a new Prometheus export view `prometheus-export` to monitor cron.
  [aduchene]
- Complete tests about `MeetingAgendaAPIView`.
  [aduchene]
- Rename `institution_locations` view name to `institution-locations`.
  [aduchene]

## Release 2.0.6

**Date:** 2024-12-19


### plonemeeting.portal.core (2.0.4 → 2.0.5)

#### Version 2.0.5 (2024-12-19)

- DELIBE-12: Avoid a "@@confirm-action" on `Institution` creation.
  [aduchene]
- DELIBE-29: Add ZoomControl back on institutions map
  [aduchene]
- DELIBE-180: Fix some issues when an `Institution.representatives_mappings` could be None.
  [aduchene]

## Release 2.0.5

**Date:** 2024-10-23


### plonemeeting.portal.core (2.0.3 → 2.0.4)

#### Version 2.0.4 (2024-10-23)

- DELIB-11: Fixed an issue with next/prev navigation on `ItemView` when items are not in correct order
  in the meeting folder.
  [aduchene]
- DELIBE-3: Add meeting date in the title of `PreSyncForm` and `PreImportForm`.
  [aduchene]

## Release 2.0.4

**Date:** 2024-10-11


### collective.timestamp (1.0a1 → 1.0a2)

*No changelog entries found.*

## Release 2.0.3

**Date:** 2024-10-10


### plonemeeting.portal.core (2.0.2 → 2.0.3)

#### Version 2.0.3 (2024-10-10)

- Removed ipdb.
  [aduchene]

## Release 2.0.2

**Date:** 2024-10-08


### plonemeeting.portal.core (2.0.1 → 2.0.2)

#### Version 2.0.2 (2024-10-08)

- Fixed call to `@@update_meeting` and `@@force_reimport_meeting` that was broken
  because we were passing the `decisions` folder instead the `Institution`.
  [gbastien]
- Fixed issue in pre-sync form when an item is removed and classifier field is used.
  [aduchene]
- Fixed issue with anonymous that could not download the timestamp field on `Publication`.
  [aduchene]

## Release 2.0.1

**Date:** 2024-10-02


### plonemeeting.portal.core (2.0.0 → 2.0.1)

#### Version 2.0.1 (2024-10-02)

- Fixed wrong link on `preview_meeting.pt`.
  [aduchene]
- Adapted `meeting_workflow` so `Editor` may change a meeting `review_state`
  and not only the `Owner`.  `Owner` is not more managed by `meeting_workflow`.
  Fix meeting `review_state` could not be changed by another user than the `Owner`.
  [gbastien]
- Fixed publication effective date not reindexed after publish.
- Splitted `avis` `document_type` in 3 `document_types`
  (`avis`, `avis-enquete-publique` and `avis-reunion-information`),
  `avis` `id` kept for backward compatibility for publications already created.

#### Version 2.0.0b1 (2024-09-17)

- Plone 6 compatibility.
  [aduchene]
- Theme extracted to `plonetheme.deliberations` package.
  [aduchene]
- Use latest Python 3.12 and Plone 6.0.13.
  [aduchene]
- "Publications" feature :

  - Rename "meetings" folder to "decisions".
  - Use `collective.autopublishing` to manage automatic publishing of publications.
  - Use `collective.timestamp` to manage publication timestamping.
  - Use `imio.webspellchecker` to have better webspellchecking.
  - Add `Publication` content type.
  - Add `Publication` views and faceted navigation.
  - Add custom workflows to manage publications and folders.
  - Add new groups `*-publications-manager` for each institution to manage publications.
  - Add some unit tests about the feature.
  - Add an upgrade step to migrate meetings and items in decisions folder.
  - Miscellaneous fixes and tweaks to make it work nicely.

  [gbastien, laulaz, aduchene]

### plonetheme.deliberations (1.0b1 → 1.0)
  - Plone 6 ready.
    [aduchene]
  - publications theming.
    [aduchene]
