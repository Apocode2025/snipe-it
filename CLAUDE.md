# CLAUDE.md – Snipe-IT (Apotheken-Fork)

> Dieser Abschnitt ist fork-spezifisch und steht bewusst **oberhalb** von `<laravel-boost-guidelines>`:
> `php artisan boost:update` erzeugt nur den Block zwischen den Tags neu. Bei Widersprüchen gelten die
> **Datenschutz-Regeln** unten vorrangig.

## Zweck

Öffentlicher Fork von Snipe-IT (Open-Source-Asset-/Lizenzverwaltung, AGPLv3), der intern in einer
Apotheke für IT-Inventar eingesetzt werden soll. Datenschutz (DSGVO, Umfeld mit Gesundheitsdaten) hat
oberste Priorität. Upstream-Code wird möglichst nicht verändert, Anpassungen laufen über `.env` und
Admin-Einstellungen.

## Stack

- PHP `^8.2` (keine 8.3+-Syntax, siehe `.ai/rules/php-version.md`), Laravel 12 in Laravel-10-Struktur,
  Livewire 4 für einzelne Widgets, Blade + AdminLTE 2 / Bootstrap 3.
- Frontend: Laravel Mix (webpack), **kein Vite**: `npm run dev` / `npm run watch` / `npm run prod`.
- DB: MySQL/MariaDB in Produktion; Tests laufen auch mit SQLite. PHPUnit 11 + ParaTest.
- Benötigte PHP-Extensions u. a.: `bcmath`, `ldap`, `gd`, `intl`, `mbstring`, `pdo_sqlite`/`pdo_mysql`, `zip`, `sodium`.

## Build & Tests (im Cloud-Container verifiziert)

```bash
# Fehlende Extensions (Ubuntu, PHP 8.3)
apt-get update -q && apt-get install -y php8.3-bcmath php8.3-ldap

# Abhängigkeiten. Hinter dem Agent-Proxy ist api.github.com gesperrt → --prefer-source (git clone).
# phpstan/phpstan hat nur ein Zip-Dist; dafür vorher den Composer-Cache befüllen (siehe Environment-Setup-Script).
COMPOSER_ALLOW_SUPERUSER=1 composer install --no-interaction --no-scripts --no-progress --prefer-source

# Test-Umgebung wie in .github/workflows/tests-sqlite.yml
cp .env.testing.example .env && cp .env.testing.example .env.testing
touch database/database.sqlite
php artisan key:generate && php artisan passport:keys
chmod 600 storage/oauth-private.key storage/oauth-public.key

# Schnelle Teilmenge (~1,5 min, 811 Tests)
DB_CONNECTION=sqlite php artisan test --testsuite=Unit
# Einzelne Datei / komplette Suite (~7400 Tests, dauert deutlich länger)
DB_CONNECTION=sqlite php artisan test tests/Feature/Users
DB_CONNECTION=sqlite php artisan test --parallel
```

- Formatierung nach PHP-Änderungen: `vendor/bin/pint --dirty --format agent`.
- Statische Analyse: `composer analyse:phpstan`.
- Nach Config-/Routen-Änderungen: `php artisan optimize:clear`.

## Code-Konventionen (Kurzfassung)

- Vor dem Bearbeiten `.ai/rules/index.md` lesen und die passenden Regel-Dateien befolgen.
- Web-Controller in `app/Http/Controllers/`, API in `app/Http/Controllers/Api/` immer über Transformer
  (`app/Http/Transformers/`); Autorisierung ausschließlich über Policies; jede UI-Route mit Breadcrumb.
- Bestehende Struktur und Namenskonventionen der Nachbardateien übernehmen; keine neuen Abhängigkeiten
  ohne Freigabe; Tests für Verhaltensänderungen (Factories, keine echten Daten).

## Datenschutz-Regeln (verbindlich)

### Harte Regeln

1. **Niemals echte Personen-, Patienten-, Kunden- oder Mitarbeiterdaten** anlegen, importieren, in Tests,
   Fixtures, Seeds, Screenshots, Logs, Issues oder Commits verwenden. Nur synthetische Testdaten
   (Factories/Faker, `example.com`/`example.org`, RFC-5737-IPs wie `192.0.2.x`).
2. **Keine Secrets** (Passwörter, Tokens, API-Keys, `APP_KEY`, OAuth-/LDAP-/SMTP-Zugangsdaten, private
   Schlüssel) und **keine echten Hostnamen/IP-Adressen** der Apotheke ins Repo. Werte gehören in eine
   lokale `.env` (ist in `.gitignore`).
3. **Keine Issues, PRs oder Kommentare im Upstream-Projekt** (`grokability/snipe-it`). PRs nur an den Fork:
   immer `--repo Apocode2025/snipe-it --base master` angeben (ohne `--repo` zielt `gh` bei Forks auf Upstream).
4. **Nicht direkt auf `master` pushen**; Arbeit auf Feature-Branches (z. B. `claude/...`).
5. Keine Datenbank-Dumps, Backups, Exporte (CSV/XLSX), Uploads, Logs oder `storage/`-Inhalte committen.
6. Keine Telemetrie, Tracking, externen CDNs/Fonts oder neue Outbound-Verbindungen einbauen.

### Repo-spezifisch

- Der Secret-Scan `.github/workflows/secret-scan.yml` (gitleaks) läuft bei jedem Push/PR über die neuen
  Commits. Ein Fund wird nicht per Allowlist „weggeklickt“, sondern das Secret entfernt **und rotiert**.
- In versionierten Test-Templates (`.env.testing.example`, `.env.tests`, `.env.unit-tests`,
  `.env.dusk.example`) stehen öffentlich bekannte Test-`APP_KEY`s – **nie** in Produktion verwenden.
- `.env.docker` / `.env.dev.docker` enthalten das Standard-DB-Passwort `changeme1234`; Ansible/Vagrant
  nutzt `vagrant`; `UserFactory` setzt für alle Testnutzer `password`; `SettingsSeeder` aktiviert LDAP
  gegen den öffentlichen Testserver `ldap.forumsys.com`. **Nur Entwicklung** – `db:seed` nie in Produktion.
- Produktion: `composer install --no-dev` (Debugbar, Telescope, Boost, Ignition-Extras bleiben draußen).
- Bei SQLite-Tests entsteht `database/database.sqlite`; ignoriert, aber nie mit echten Daten befüllen.

### Externe Verbindungen („Nach-Hause-Telefonieren“) – Befund & Abschalten

Es gibt **keinen** Update-Check, **keine** Telemetrie und **kein** Analytics; Assets und Fonts werden lokal
ausgeliefert. Externe Verbindungen entstehen nur durch optionale Integrationen oder den Browser:

| Quelle | Standard | Abschalten |
| --- | --- | --- |
| Gravatar über `UserPresenter` (MD5 der E-Mail an gravatar.com) | aus, solange `default_avatar` gesetzt ist; `load_remote=1` | Admin → Einstellungen → Branding: „Remote-Avatare laden“ aus (`load_remote=0`), Standard-Avatar gesetzt lassen |
| Gravatar-Vorschau auf der Profilseite (`resources/views/account/profile.blade.php`) | **immer an**, wenn kein Avatar hochgeladen ist (lädt `secure.gravatar.com`, ignoriert `load_remote`) | nur per Code-Änderung oder Sperre von `*.gravatar.com` an Proxy/Firewall; Workaround: Avatar hochladen |
| Google Static Maps im Info-Panel (Standortadressen an Google) | aus | `GOOGLE_MAPS_API` leer lassen |
| Google-Login-Avatare (URL von Google) | aus | Google-Login nicht aktivieren |
| Rollbar-Fehlerberichte | aus | `ROLLBAR_TOKEN` nicht setzen |
| Log-Versand Slack / Papertrail | aus | `LOG_CHANNEL` nicht auf `slack`/`papertrail`; `LOG_SLACK_WEBHOOK_URL`, `PAPERTRAIL_URL` leer |
| Ignition „Share to Flare“ | nur bei `APP_DEBUG=true` | `APP_DEBUG=false` |
| Webhooks (Slack/Teams/Google Chat/generisch) – senden Asset- und Personennamen | aus | Admin → Integrationen leer lassen |
| Sync-Adapter/MDM (Intune, Jamf, Google Workspace …), AppleDB-Bilder (`api.appledb.dev`) | aus | nicht konfigurieren; `pull_model_images` aus |
| Google OAuth, SAML, LDAP, OIDC-API, Remote-User-Login | aus | nur gezielt aktivieren |
| Mail: `.env.example` nennt Amazon SES (US-Region) als Beispiel | – | eigenen/EU-Mailserver in `MAIL_HOST` eintragen |
| S3 für Uploads/Backups, Pusher/Broadcast | aus (`local`, `null`) | so lassen |
| Footer-Links (GitHub, Discord, snipeitapp.com …) | an (nur Links, keine Requests) | Admin → Einstellungen: `support_footer`/`version_footer` auf aus/nur Admin |

Hinweis: Die CSP (`app/Http/Middleware/SecurityHeaders.php`) erlaubt `gravatar.com` und Google-Maps-Hosts
fest im Code; das ist nur per Code-Änderung einschränkbar.

### Datenschutzrelevante Defaults – empfohlene `.env` für den Betrieb

```dotenv
APP_DEBUG=false                 # Default false – nie in Produktion aktivieren (zeigt Daten, deaktiviert CSP)
APP_FORCE_TLS=true              # Default false
SECURE_COOKIES=true             # Default false
ENABLE_HSTS=true                # Default false
ENCRYPT=true                    # Session-Verschlüsselung, Default false
SESSION_LIFETIME=480            # Default 12000 Minuten (~8 Tage)
EXPIRE_ON_CLOSE=true            # Default false
API_TOKEN_EXPIRATION_YEARS=1    # Default 15
CORS_ALLOWED_ORIGINS=https://<interner-host>   # Default null => "*" für api/*, oauth/*, mcp/*
LOG_LEVEL=warning               # nicht debug
BACKUP_ENV=false                # Default true: Backup-ZIP enthält sonst .env mit allen Passwörtern
APP_TRUSTED_PROXIES=<eigener-reverse-proxy>    # Beispielwerte ersetzen, sonst falsche IPs in Logs
```

Weitere Punkte (nur dokumentiert, kein Upstream-Umbau):

- **Login-Protokoll**: `login_attempts` speichert Benutzername, IP und User-Agent jedes Logins, ohne
  automatische Löschfrist → per Cron `php artisan snipeit:purge-logins` (leert die Tabelle) gemäß Löschkonzept.
- **Aktivitätslog**: `action_logs` speichert IP und User-Agent, kein zeitbasiertes Löschen; Exporte enthalten
  diese Felder. Aufbewahrung im Verarbeitungsverzeichnis festlegen.
- **LDAP-Log** `storage/logs/ldap.log` ist fest auf `debug` und wird nicht rotiert (enthält DNs/Benutzernamen)
  → per logrotate begrenzen oder `LDAP_LOG_PATH=/dev/null`.
- **Backups** (`snipeit:backup`, wöchentlich via Scheduler) enthalten DB-Dump, Uploads (Signaturen, EULAs),
  OAuth-Schlüssel und ggf. `.env`, **unverschlüsselt** → verschlüsselt und zugriffsbeschränkt ablegen.
- **Passwortrichtlinie**: Mindestlänge im Setup 10, keine Komplexitäts-/„häufige Passwörter“-Prüfung, 2FA
  nicht erzwungen → in Admin → Sicherheit verschärfen und 2FA erzwingen.
- **Setup-Assistent**: Option „Zugangsdaten per E-Mail senden“ verschickt das Admin-Passwort im Klartext – nicht nutzen.
- **Löschen**: `snipeit:purge` entfernt soft-gelöschte Datensätze endgültig; `snipeit:purge-eula-pdfs
  --older-than-days=N` alte Signaturen/EULAs. UI-Purge nur mit `ALLOW_DATA_PURGE=true`.

<laravel-boost-guidelines>
=== .ai/snipe-it-architecture rules ===

# Snipe-IT Architecture

## Controllers

Two parallel controller trees:

- `app/Http/Controllers/` — web/UI controllers returning Blade views.
- `app/Http/Controllers/Api/` — REST API controllers returning JSON, consumed by datatables and select2.

Both trees use the same subdirectory groupings: `Assets/`, `Licenses/`, `Users/`, `Accessories/`, `Consumables/`, `Components/`, `Kits/`, `Account/`, `Auth/`.

## API Transformers

Every API controller returns data through a **Transformer** in `app/Http/Transformers/`. Never return raw model attributes from an API controller. `DatatablesTransformer` wraps paginated results.

```php
return (new AssetsTransformer)->transformAssets($assets, $assets->count());
```

## Authorization

- All authorization goes through **Policies** in `app/Policies/`.
- `CheckoutablePermissionsPolicy` is the base for assets, licenses, accessories, and consumables.
- Its `checkout()` / `checkin()` methods accept `$item = null`, so `@can('checkout', \App\Models\Asset::class)` works without an instance.

## Routes

- UI routes live in `routes/web.php` **and** in the per-entity files under `routes/web/` (`hardware.php`, `users.php`, `licenses.php`, `accessories.php`, `components.php`, `consumables.php`, `kits.php`, `models.php`, `fields.php`, `locations.php`). Check both when adding or locating a UI route.
- API routes are in `routes/api.php`.
- Breadcrumbs are defined inline with `->breadcrumbs(fn (Trail $trail) => ...)` from `tabuna/breadcrumbs`. **Every UI route should have a breadcrumb.**
- Some route names contain slashes rather than dots. For example, use `route('reports/unaccepted_assets')`.

## Full Multiple Company Support (FMCS)

`Setting::getSettings()->full_multiple_companies_support == '1'` gates company-scoped filtering. The select2 endpoints (`selectlist()` methods) accept a `companyId` query param:

```php
if ((Setting::getSettings()->full_multiple_companies_support == '1') && ($request->filled('companyId'))) {
    $query->where('table.company_id', $request->input('companyId'));
}
```

Wire it up from Blade with `data-company-id="{{ $user->company_id }}"`.

## Select2 AJAX Dropdowns

Use `class="js-data-ajax"` with `data-endpoint="hardware|licenses|consumables|..."`. `snipeit.js` auto-initializes these, forwarding `data-company-id` as `companyId` and `data-asset-status-type` as `statusType` to the API.

## Checkout Redirect Flow

After checkout, `Helper::getRedirectOption()` reads `$request->redirect_option`. To redirect back to the assigned user, the form must set:

- `redirect_option=target`
- `checkout_to_type=user`
- `assigned_user={{ $user->id }}`

## Global View Variables

`$snipeSettings` is shared with every view by `SettingsServiceProvider`. Use it directly in Blade — do not pass `Setting::getSettings()` from the controller.

## Key Helper Methods (`app/Helpers/Helper.php`)

- `Helper::deployableStatusLabelList()` — status labels for checkout forms.
- `Helper::defaultChartColors(int $index = 0)` — 10-color chart palette.
- `Helper::getRedirectOption($request, $id, $table, $item_id = null)` — post-checkout redirect logic.

=== .ai/snipe-it-stack rules ===

# Snipe-IT Stack & Tooling

## Frontend Is Laravel Mix, Not Vite

- Assets are built with **Laravel Mix (webpack)** via `webpack.mix.js`. This project has no `vite.config.js` and no Vite manifest.
- There is **no `npm run build` script**. Ignore any generic guidance that tells you to run it. Use:
    - `npm run dev` — development build
    - `npm run watch` — rebuild on change
    - `npm run prod` — production build
- If the user doesn't see a frontend change, ask them to run `npm run dev` or `npm run watch`.

## UI Layer

- **AdminLTE 2 / Bootstrap 3** Blade views. There is no Inertia.
- **Livewire v4 is installed** and used for discrete widgets in `app/Livewire` (e.g. `Importer`, `CustomFieldEditor`, `LdapSettings`). It is not the primary UI layer.
- Default to a Blade view plus a standard controller. Only reach for Livewire when extending an existing Livewire component or when the user asks for it.

## Charts

- **Chart.js v2.9.4**, bundled at `public/js/dist/Chart.min.js`.
- Use the **v2 API**, not v3. For example, the chart type is `horizontalBar` (v3 removed it in favor of `indexAxis`).
- Use `Helper::defaultChartColors()` for the 10-color palette.

## Commands

```bash
# Clear caches after config/route changes
php artisan optimize:clear

# Coverage reports (served by Laravel Herd)
herd coverage
```

=== foundation rules ===

# Laravel Boost Guidelines

## Foundational Context

This application is a Laravel application that MUST run on PHP 8.2 through 8.5. `composer.json` requires `"php": "^8.2"` and `config.platform.php = "8.2"` keeps the lockfile 8.2-compatible, so never use syntax or APIs that require PHP 8.3+. Always use the APIs that match the installed major version of each package. Do not assume a newer version just because your local PHP is newer.

Before relying on a package's API, confirm its installed version:
- PHP packages: run `composer show --direct` to list direct dependencies with versions, or `composer show <vendor/package>` for a single package.
- JS packages: check `package.json` for the installed versions.

## Skills Activation

This project has domain-specific skills available in `**/skills/**`. You MUST activate the relevant skill whenever you work in that domain—don't wait until you're stuck.

## Conventions

- You must follow all existing code conventions used in this application. When creating or editing a file, check sibling files for the correct structure, approach, and naming.
- Use descriptive names for variables and methods. For example, `isRegisteredForDiscounts`, not `discount()`.
- Check for existing components to reuse before writing a new one.

## Verification Scripts

- Do not create verification scripts or tinker when tests cover that functionality and prove they work. Unit and feature tests are more important.

## Application Structure & Architecture

- Stick to existing directory structure; don't create new base folders without approval.
- Do not change the application's dependencies without approval.

## Frontend Bundling

- If a frontend change doesn't show in the UI or you get a "Unable to locate file in Vite manifest" error, run `npm run build` or ask the user to run `npm run dev`.

## Documentation Files

- You must only create documentation files if explicitly requested by the user.

=== boost rules ===

# Laravel Boost

## Tools

- Laravel Boost is an MCP server with tools designed specifically for this application. Prefer Boost tools over manual alternatives like shell commands or file reads.
- Use `database-query` to run read-only queries against the database instead of writing raw SQL in tinker.
- Use `database-schema` to inspect table structure before writing migrations or models.
- Use `get-absolute-url` to resolve the correct scheme, domain, and port for project URLs. Always use this before sharing a URL with the user.
- Use `browser-logs` to read browser logs, errors, and exceptions. Only recent logs are useful, ignore old entries.

## Searching Documentation (IMPORTANT)

- Use `search-docs` before changes that depend on Laravel ecosystem APIs, behavior, configuration, or version-specific syntax. Skip it for copy-only edits and other changes where package documentation is irrelevant. Reuse sufficient results already in context instead of searching again.
- Pass a `packages` array to scope results when you know which packages are relevant.
- Use multiple broad, topic-based queries: `['rate limiting', 'routing rate limiting', 'routing']`. Expect the most relevant results first.
- Do not add package names to queries because package info is already shared. Use `test resource table`, not `filament 4 test resource table`.

### Search Syntax

1. Use words for auto-stemmed AND logic: `rate limit` matches both "rate" AND "limit".
2. Use `"quoted phrases"` for exact position matching: `"infinite scroll"` requires adjacent words in order.
3. Combine words and phrases for mixed queries: `middleware "rate limit"`.
4. Use multiple queries for OR logic: `queries=["authentication", "middleware"]`.

## Project Rules

- This project contains committed, area-grouped rules in `.ai/rules` when that directory exists, including path-scoped framework guidelines under `.ai/rules/boost`. Before you enter plan mode or create/edit any file, you MUST first: open @.ai/rules/index.md (it maps file globs to rule files), read every rule file whose globs cover the path(s) in scope, and run `grep -rin 'keyword' .ai/rules` to catch what a path match alone misses. Do not write code until you have read and are following every matching rule. If `.ai/rules` does not exist, continue without it.

## Artisan

- Run Artisan commands directly via the command line (e.g., `php artisan route:list`). Use `php artisan list` to discover available commands and `php artisan [command] --help` to check parameters.
- Inspect routes with `php artisan route:list`. Filter with: `--method=GET`, `--name=users`, `--path=api`, `--except-vendor`, `--only-vendor`.
- Read configuration values using dot notation: `php artisan config:show app.name`, `php artisan config:show database.default`. Or read config files directly from the `config/` directory.

## Tinker

- Execute PHP in app context for debugging and testing code. Do not create models without user approval, prefer tests with factories instead. Prefer existing Artisan commands over custom tinker code.
- Always use single quotes to prevent shell expansion: `php artisan tinker --execute 'Your::code();'`
  - Double quotes for PHP strings inside: `php artisan tinker --execute 'User::where("active", true)->count();'`

=== php rules ===

# PHP

- Always use curly braces for control structures, even for single-line bodies.
- Use PHP 8 constructor property promotion: `public function __construct(public GitHub $github) { }`. Do not leave empty zero-parameter `__construct()` methods unless the constructor is private.
- Use explicit return type declarations and type hints for all method parameters: `function isAccessible(User $user, ?string $path = null): bool`
- Use TitleCase for Enum keys: `FavoritePerson`, `BestLake`, `Monthly`.
- Prefer PHPDoc blocks over inline comments. Only add inline comments for exceptionally complex logic.
- Use array shape type definitions in PHPDoc blocks.

=== deployments rules ===

# Hosting

Snipe-IT can be run several ways, and there's no single right answer:

- **Self-hosted**, on your own servers or infrastructure. Fully supported,
  and plenty of installs run this way long-term.
- **Grokability-managed hosting**, run by Snipe-IT's own maintainers on
  infrastructure purpose-built for this application - see
  https://snipeitapp.com/pricing. Support and Enterprise contracts
  (https://snipeitapp.com/support) are available through Grokability
  regardless of which hosting option is in use.
- **Other platforms**, such as Laravel Cloud, DigitalOcean, Linode, or any
  other host that can run PHP or Laravel applications.

If a user mentions they're on (or moving to) Grokability-managed hosting,
that constrains what changes are safe to suggest: Grokability hosts
untouched-source Snipe-IT installs only, so their fleet can be updated
uniformly. Some `.env` configuration changes are fine and expected - that's
the intended way to configure a hosted install - but not all of them: some
settings (the database driver, for example) aren't user-changeable on
Grokability hosting, and some changes require moving to a different plan
tier (e.g. Small-Business) rather than being available on every plan. Edits
to application code, vendor files, or anything else that would diverge the
install from stock Snipe-IT aren't compatible with that hosting arrangement
at all, and shouldn't be proposed as a solution without flagging that
trade-off first.

Snipe-IT is open source (AGPLv3): if a code change seems broadly useful
rather than install-specific, a pull request is always an option. Whether
it gets merged is a separate, much pickier question - this doesn't change
the guidance above for anyone already on (or heading toward) Grokability
hosting today.

=== herd rules ===

# Laravel Herd

- The application is served by Laravel Herd at `https?://[kebab-case-project-dir].test`. Use the `get-absolute-url` tool to generate valid URLs. Never run commands to serve the site. It is always available.
- Use the `herd` CLI to manage services, PHP versions, and sites (e.g. `herd sites`, `herd services:start <service>`, `herd php:list`). Run `herd list` to discover all available commands.

=== tests rules ===

# Test Enforcement

- Add or update tests for behavior and logic changes when a test provides meaningful regression coverage.
- Pure copy, styling, and layout-only changes do not require new or updated tests.
- When test coverage applies, run the affected tests and ensure they pass.
- Test the changed behavior and its important failure modes, but do not add tests beyond them.
- Read the `testing-best-practices` skill before writing tests.

=== laravel/core rules ===

# Do Things the Laravel Way

- Use `php artisan make:` commands to create new files (i.e. migrations, controllers, models, etc.). You can list available Artisan commands using `php artisan list` and check their parameters with `php artisan [command] --help`.
- If you're creating a generic PHP class, use `php artisan make:class`.
- Pass `--no-interaction` to all Artisan commands to ensure they work without user input. You should also pass the correct `--options` to ensure correct behavior.

## URL Generation

- When generating links to other pages, prefer named routes and the `route()` function.

=== laravel/v12 rules ===

# Laravel 12

- CRITICAL: ALWAYS use `search-docs` tool for version-specific Laravel documentation and updated code examples.
- This project upgraded from Laravel 10 without migrating to the new streamlined Laravel file structure.
- This is perfectly fine and recommended by Laravel. Follow the existing structure from Laravel 10. We do not need to migrate to the new Laravel structure unless the user explicitly requests it.

## Laravel 10 Structure

- Middleware typically lives in `app/Http/Middleware/` and service providers in `app/Providers/`.
- There is no `bootstrap/app.php` application configuration in a Laravel 10 structure:
    - Middleware registration happens in `app/Http/Kernel.php`
    - Exception handling is in `app/Exceptions/Handler.php`
    - Console commands and schedule register in `app/Console/Kernel.php`
    - Rate limits likely exist in `RouteServiceProvider` or `app/Http/Kernel.php`

=== pint/core rules ===

# Laravel Pint Code Formatter

- If you have modified any PHP files, you must run `vendor/bin/pint --dirty --format agent` before finalizing changes to ensure your code matches the project's expected style.
- Do not run `vendor/bin/pint --test --format agent`, simply run `vendor/bin/pint --format agent` to fix any formatting issues.

</laravel-boost-guidelines>
