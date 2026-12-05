# Final review

## Fixed
- `Model/SchemaDefinition.php`, `Model/SchemaDefinitionValues.php`: removed duplicate copies of the classes in `src/Model/` (same FQCN, outside the PSR-4 path; would cause duplicate class errors in the manifest).
- `src/Extensions/SchemaExtension.php`: JSON-LD output now uses `JSON_HEX_TAG | JSON_HEX_AMP` so content like `</script>` cannot break out of the script tag (XSS).
- `src/Extensions/SchemaExtension.php`: raw schema JSON shown in the CMS `<pre>` is now HTML-escaped (XSS).
- `src/SchemaBuilder.php`: `unserialize()` of cached data now uses `allowed_classes => false`.

## ⚠️ Upgrade work still to do
- `src/ComposerCleanup/SpatieCleanup.php`: deletes files in `vendor/` and runs `exec('composer dump-autoload')` on every flush; risky, review whether it is wanted.
- `composer.json`: `sunnysideup/array2ul` is `dev-main`; confirm it supports Silverstripe 6. The extension also uses `silverstripe/versioned-admin` and `silverstripe/siteconfig` classes which are not required in composer.json.
- `src/Builders/BreadcrumbsSchema.php`: `$breadcrumbs` is not initialised before use, and `Page` is not imported in docblock (cosmetic).
- `*.orig` files remain in the repo and can be deleted.
