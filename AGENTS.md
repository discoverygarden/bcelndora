> Draft for the module's owners to edit; written from the repo at onboarding to dg-agent-bot. Correct and extend it.

# bcelndora: instructions for coding agents

This is `discoverygarden/bcelndora`, a customization module for one customer's Islandora
installation (composer description: "Customizations for ..." that installation). It is the profile's
`<client>dora` kind of module, so it serves a single site rather than many. Default branch: `main`.

## What it does

- **Theme layer on `dgi_i8_base`** (`bcelndora.module`): theme suggestions and templates for the
  `person` taxonomy term view and a custom pager (`templates/`), a `theme_overrides` library
  (`bcelndora.libraries.yml`, `scss/styles.scss`) attached only when the active theme is `dgi_i8_base`,
  and `hook_library_info_alter` that unsets the theme's own `framework` CSS (`scss/style.scss`) so
  this module's SCSS replaces it. SCSS is compiled at runtime by `scss_compiler` (hooks for import
  paths and variables read `dgi_i8_base`'s `scss/`). Component SCSS is under `scss/`.
- **Migrations** (`migrations/*.yml`): terms (licenses, institution/culture stubs, person from MADS),
  person thumbnail file/media. Groups `foxml_to_dgis` and `islandora`. `mods_to_migrate_mods/` holds an XSL.
- **Migrate-alter plugins** (`src/Plugin/dgi_migrate_alter/{foxml,spreadsheet}`): alter `dgi_migrate`
  migrations (nodes, stubs, files, media, person and corporate-body terms).
- **Drush command** `bcelndora:remove-handle-values` (`src/Drush/Commands`, attribute-based,
  options `--dry-run`, `--only-if-value`, `--logging`): batches of 100 over `islandora_object`
  nodes with `accessCheck(FALSE)`.
- No services file, routing, config schema or install config.

## Support

- Drupal: `^10 || ^11` (`bcelndora.info.yml`). PHP: unknown, not declared. TODO(owners): confirm.
- `composer.json` requires only `discoverygarden/dgi_migrate: ^3`. The code also relies on
  `scss_compiler`, the `dgi_i8_base` theme and Drush, none declared (`.info.yml` lists only
  `drupal:migrate`). TODO(owners): intended, or should they be declared?
- Drush version: unknown. TODO(owners).

## Tests and lint

- CI: `lint.yml` only (discoverygarden/CodeSniffer `lint.yml@v1`, on PRs to `main`). No phpunit
  workflow and no `tests/`: verify in a browser, and with the migrations or Drush command by running them.
- The Drupal/PHP matrix lives in the shared workflow, not here. TODO(owners): confirm what it covers.

## Release

`semver.yml` (`pull_request_target`, closed, on `main`) calls discoverygarden/auto-semver `@v1`.
Branch from and PR to `main`. Latest tag seen at clone: `v0.17.2`. Pre-1.0: TODO(owners): say how
bumps are read before 1.0.

## Risky to change

- **Migration ids, source ids and process/destination keys**: rows are tracked in map tables on
  live sites; changing them re-imports or orphans content. Say what a site must run.
- **The Drush command deletes data** (`field_handle` values) with access checks off. Keep `--dry-run` working.
- **The `framework` CSS unset and SCSS variable hooks** depend on `dgi_i8_base` internals
  (`scss/style.scss`, `dgi_i8_base_scss_compiler_variables_alter`); a theme change can break them.
- **`docs/`** are deployment, SAML and migration runbooks for the customer and name them. Do not
  copy names, hosts or contacts from `docs/`, `README.md` or `docs/resources/` into PRs, commits or comments.
  TODO(owners): confirm who can read this repo.
