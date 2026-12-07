# Upgrading to Silverstripe CMS 6

## Requirements

⚠️ **BREAKING CHANGE:** Silverstripe 4 and 5 are no longer supported.

- `silverstripe/framework` is now `^6.0` (was `^4 || ^5`). Upgrade your project to Silverstripe CMS 6 before installing this version.
- `sunnysideup/array2ul` changed from `5.x-dev` to `dev-main`.
- `silverstripe/siteconfig`, `silverstripe/versioned` and `silverstripe/versioned-admin` are now required in `composer.json` (the module uses classes from all three).

**🚨 CRITICAL REVIEW REQUIRED: `sunnysideup/array2ul` is pinned to `dev-main`, an unstable branch. Confirm it supports Silverstripe 6 and pin to a tagged release when one is available. Your project may need `"minimum-stability": "dev"` or an explicit `@dev` constraint to install it.**

## Removed classes

⚠️ **BREAKING CHANGE:** Removed the duplicate `Model/SchemaDefinition.php` and `Model/SchemaDefinitionValues.php` (top-level `Model/` folder). They had the same FQCNs as the classes in `src/Model/`, which remain. The removed copies sat outside the PSR-4 path and caused duplicate class errors in the manifest.

- Delete any stale copies of these files in your project or deployment.
- Run `dev/build?flush=1` after upgrading.

## Known issues to resolve manually

**🚨 CRITICAL REVIEW REQUIRED: `src/ComposerCleanup/SpatieCleanup.php` deletes files in `vendor/` and runs `exec('composer dump-autoload')` on every flush. This is risky, especially in production or read-only deployments. Review whether you want it, and disable or remove it if not.**

## Housekeeping

- `composer.json` was reformatted to 2-space indentation (no functional change).
- Added `.editorconfig`; added `.agents/` to `.gitignore`.
