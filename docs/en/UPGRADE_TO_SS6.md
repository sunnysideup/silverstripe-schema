# Upgrading to Silverstripe CMS 6

## Requirements

⚠️ **BREAKING CHANGE:** Silverstripe 4 and 5 are no longer supported.

- `silverstripe/framework` is now `^6.0` (was `^4 || ^5`). Upgrade your project to Silverstripe CMS 6 before installing this version.
- `sunnysideup/array2ul` changed from `5.x-dev` to `dev-main`.

**🚨 CRITICAL REVIEW REQUIRED: `sunnysideup/array2ul` is pinned to `dev-main`, an unstable branch. Confirm it supports Silverstripe 6 and pin to a tagged release when one is available. Your project may need `"minimum-stability": "dev"` or an explicit `@dev` constraint to install it.**

**🚨 CRITICAL REVIEW REQUIRED: The extension uses classes from `silverstripe/versioned-admin` and `silverstripe/siteconfig`, but neither is declared in `composer.json`. Require them in your project (or add them to the module's requirements) if you don't already have them.**

## Removed classes

⚠️ **BREAKING CHANGE:** Removed the duplicate `Model/SchemaDefinition.php` and `Model/SchemaDefinitionValues.php` (top-level `Model/` folder). They had the same FQCNs as the classes in `src/Model/`, which remain. The removed copies sat outside the PSR-4 path and caused duplicate class errors in the manifest.

- Delete any stale copies of these files in your project or deployment.
- Run `dev/build?flush=1` after upgrading.

## Security fixes

- JSON-LD output in `SchemaExtension` is now encoded with `JSON_HEX_TAG | JSON_HEX_AMP`. Content containing `</script>` can no longer break out of the script tag (XSS). Output now contains `\u003C`, `\u003E` and `\u0026` instead of `<`, `>` and `&`. This is equivalent for JSON parsers, but update any tests that compare the raw string.
- The raw schema JSON shown in the CMS "Raw Data" `<pre>` is now HTML-escaped (XSS).
- `SchemaBuilder` now calls `unserialize()` on cached data with `allowed_classes => false`. Cached values must be plain arrays and scalars.

⚠️ **BREAKING CHANGE:** If your custom builders put objects into the schema cache, they will no longer be restored (they become `__PHP_Incomplete_Class`). Return plain arrays from builders, then flush the `schema_org` cache.

## Known issues to resolve manually

**🚨 CRITICAL REVIEW REQUIRED: `src/ComposerCleanup/SpatieCleanup.php` deletes files in `vendor/` and runs `exec('composer dump-autoload')` on every flush. This is risky, especially in production or read-only deployments. Review whether you want it, and disable or remove it if not.**

**🚨 CRITICAL REVIEW REQUIRED: `src/Builders/BreadcrumbsSchema.php` uses `$breadcrumbs` without initialising it, so it can raise errors or warnings on PHP 8+. `Page` is also not imported in the docblock. Initialise the variable (`$breadcrumbs = [];`) in the builder.**

**🚨 CRITICAL REVIEW REQUIRED: `*.orig` merge leftover files remain in the repository. Delete them.**

## Housekeeping

- `composer.json` was reformatted to 2-space indentation (no functional change).
- Added `.editorconfig`; added `.agents/` to `.gitignore`.
