# Breaking changes: 5 -> main

Compared: `5` (ccf501d) -> `main` (65c9fe4), generated 2026-12-07.

## Summary

The `main` branch requires Silverstripe 6 (PHP 8.4+), CMS, Versioned and spatie/schema-org 5. It also changes the JSON-LD output and cache handling slightly.

## Breaking changes

### PHP

- `SchemaBuilder`: cached schema data is now read with `unserialize(..., ['allowed_classes' => false])`. Cached values that contain serialized objects are no longer restored, so they come back as `__PHP_Incomplete_Class` or are rejected. Flush the `schema_org` cache after switching.
- `SchemaExtension`: the JSON-LD `<script>` output now also uses `JSON_HEX_TAG | JSON_HEX_AMP`. `<`, `>` and `&` in values are emitted as `\u003C`, `\u003E` and `\u0026`. The JSON is equivalent, but anything that string-matches the raw output may break.
- `SchemaExtension`: the CMS "Raw Data" preview is now HTML-escaped. Code that relied on the raw output there will see escaped text.
- `src/Extensions/SchemaExtension.php` moved to `src/SchemaExtension.php`. The namespace line is not in the diff, so the class name `Broarm\Schema\SchemaExtension` appears unchanged. Only code that references the old file path is affected (unconfirmed).
- `Model/SchemaDefinition.php` and `Model/SchemaDefinitionValues.php` (in the repository root, not under `src/`) were deleted. Both classes are `Broarm\Schema\Model\SchemaDefinition` and `Broarm\Schema\Model\SchemaDefinitionValues`. If you used them, you will need your own replacement. A `src/Model/` copy exists in the working tree, so the classes may still exist there (unconfirmed).
- `SpatieCleanup`: the `keep_folders` config now also keeps `vendor/spatie/schema-org/src/Concerns`. If you override this static, add that folder to your list.

### Database

- If the deleted `SchemaDefinition` and `SchemaDefinitionValues` DataObjects were in use, their tables (`SchemaDefinition`, `SchemaDefinitionValues`) are no longer managed. Back up any data before running dev/build (unconfirmed).

### Composer

- PHP: `^8.4` is now required.
- `silverstripe/framework`: `^4 || ^5` -> `^6`. Silverstripe 4 and 5 are no longer supported.
- Newly required: `silverstripe/cms ^6`, `silverstripe/siteconfig ^6`, `silverstripe/versioned ^3` and `silverstripe/versioned-admin ^3`. Sites without these packages will gain them.
- `spatie/schema-org`: `^4` -> `^5`. Custom code that uses the Spatie classes may need updating.
- `sunnysideup/array2ul`: `5.x-dev` -> `dev-main`.
