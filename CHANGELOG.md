# Release Notes for Variant Manager

## 4.4.2 - 2026-12-07

### Fixed

- Fixed Table fields exporting as `Array` instead of their rows.
- Fixed a slow database query for an attribute option's “Used by” count and delete check on stores with many variants.

## 4.4.1 - 2026-12-01

### Fixed

- Fixed Variant Attributes chips not opening for users who can't edit the field.
- Fixed the Variant Maker and CSV import note showing to users who can't edit the Variant Attributes field.

## 4.4.0 - 2026-11-06

### Added

- Added the “Enable CSV Import” setting (`enableCsvImport`), for turning off CSV import.

### Changed

- The Variant Attributes field no longer shows its note about managing values when neither the Variant Maker nor CSV import is available for the product.
- The attribute backfill job now runs batches of 100 instead of 500, the size Craft's own element jobs use.

## 4.3.2 - 2026-09-28

### Fixed

- Fixed the changelog, which was missing the 4.3.1 release notes and listed 4.3.1 changes under 4.3.0.

## 4.3.1 - 2026-09-28

### Added

- Options can now be moved to another variant attribute while no variant uses them, and only to an attribute with the same field set. A moved option keeps its field values. ([#51](https://github.com/FosterCommerce/variant-manager/issues/51))
- Added `VariantAttribute::moveIssue()` and `VariantAttributes::forgetOptionUsage()`.

### Changed

- The Variant Maker now leaves out an option that moved to another attribute, and removes a row whose options all moved.
- `VariantMakerSettings::forgetMissing()` now accepts each option's attribute ID, and drops options that moved to another attribute.

## 4.3.0 - 2026-09-28

### Added

- Added current stock to the Variant Maker preview.
- Added `Csv::productIdFromFilename()`, `Import::fromCsvData()`, `VariantAttribute::cleanName()`, `VariantAttributes::getVariantAttributesFields()`, `VariantAttributes::pairKey()`, `VariantAttributesField::pairConditionIgnoringCase()`, `VariantMaker::inventoryLocationIssue()`, `VariantMaker::planIssue()`, `VariantMaker::settingsFromJson()`, `VariantMaker::variantLimitIssue()`, and `VariantMakerSettings::isPlainDecimal()`.

### Changed

- Variant Manager now requires Craft CMS 5.10 or later, which Commerce 5.7 already requires.
- CSV imports now fail when a SKU or price is empty, a price isn't a number, a CSV that creates variants has no price column, two columns map to one field, or two sites in one store have different per-site values.
- An empty CSV cell now clears its value or restores its default, a missing column now leaves existing values alone, and Lightswitch cells now accept `true`, `yes`, and `on`.
- CSV column headers and SKUs now match regardless of letter case.
- The upload modal's “Product Type” menu now lists only the product types the user can create products in, and a zip upload now fails before queueing any file when one names a product that doesn't exist or that the user can't save.
- Imports and Variant Maker runs now write one at a time.
- The `variantAttributes()` filter now matches letter case exactly on MySQL, as it does on Postgres, and the Variant Attribute condition rule now ignores letter case.
- Attribute and option names, and the names and values saved on variants, are now trimmed, with tabs, line breaks, and special spaces replaced by plain spaces.
- `availableDisplayTypes` now defaults to `['*']`, an empty list offers only Dropdown, and `defaultDisplayType` falls back to the first offered type.
- The Variant Attributes field now says where to manage its values.
- “Generate variants” is now disabled while the builder has unsaved edits and on a named product draft, and a run now uses the settings saved when it was clicked.
- The Variant Maker's Replace mode now also deletes extra variants that share a combination, and the Variant Maker now requires an inventory location for stock when the store has more than one.
- `Csv::export()` now takes a `Product` and no longer returns `false`.

### Fixed

- Fixed a bug where importing a CSV without attribute columns removed every variant's attributes.
- Fixed a bug where a failed import could leave variants written or deleted.
- Fixed bugs where CSV imports read uppercase `.CSV` extensions, blank rows, thousands separators, currency symbols, and values containing `*` or a comma incorrectly.
- Fixed errors that occurred when an import named an unknown product type, had an invalid inventory quantity, inventory total, or Money value, wasn't UTF-8, or was larger than the server accepts.
- Fixed bugs where a zip import applied its product type to existing products of other types, and a zip with more than one period in its name showed the options for a single CSV.
- Fixed bugs where exporting a product that doesn't exist on every site failed, and reimporting an export could rename the product.
- Fixed bugs where imports and the Variant Maker could write a SKU another variant already uses.
- Fixed a bug where an import or Variant Maker error was replaced by a database error when its message was longer than 255 characters.
- Fixed a bug where the `variantAttributes()` filter on MySQL missed matching variants, treated `%` and `_` as wildcards, and failed on MariaDB.
- Fixed bugs where an attribute or option still in use could be deleted or pruned, and a Variant Attribute condition rule whose option was deleted matched every element.
- Fixed bugs where attribute and option names with commas, accents, numbers, or the words “And”, “Or”, and “Not” weren't found, were treated as one, or were renumbered.
- Fixed errors that could occur when a variant stored a malformed attribute pair or a name longer than 255 characters, or an option price modifier was typed in the user's number format.
- Fixed bugs on the Variant Attributes index where a restored record was missing, deleting an attribute could move an option to the top level, and “New option” reported no attribute while the listing was sorted.
- Fixed bugs where Variant Maker prices could be saved as `0`, read in the wrong number format, or have option price modifiers added again on each run.
- Fixed an issue where the Variant Maker's SKU summary didn't mention SKUs other products use. ([#53](https://github.com/FosterCommerce/variant-manager/issues/53))
- Fixed bugs where the Variant Maker queued runs over the product type's variant limit, set stock at every inventory location when none was chosen, and set no stock when the chosen location had been removed.
- Fixed bugs where the Variant Maker marked unchanged variants as updates, dropped a repeated row's options, and blocked saving a product whose row lost every option.
- Fixed bugs where the Variant Maker didn't work in a product slideout, editing another element in a slideout disabled “Generate variants”, a run for a deleted product wasn't logged, and the `plan` command dropped a `0` from `--select`.
- Fixed an error that occurred when the field sets migration ran again after failing partway.

### Removed

- Removed the ability to move an option to another variant attribute. ([#51](https://github.com/FosterCommerce/variant-manager/issues/51))
- Removed `Import::fromFilename()`. Use `Import::fromCsvData()` instead.
- Removed `VariantAttributes::getAllAttributesWithOptions()`, `VariantAttribute::setOptions()`, and `VariantAttribute::nameTakenUnder()`.

### Security

- Fixed a stored XSS vulnerability in the upload modal.
- Fixed a vulnerability where a zip entry's name could read and delete a CSV file outside the temporary folder.
- Fixed a vulnerability where a CSV named with only a product ID, such as `42.csv`, could update a product the user couldn't save.
- Fixed a vulnerability where the Variant Maker didn't apply site permissions or other plugins' save checks.
- Fixed a vulnerability where importing didn't apply Commerce's create permission, site permissions, or other plugins' save checks.
- Fixed a vulnerability where a user with `variant-manager:export` could export products they couldn't view.

## 4.2.2 - 2026-09-22

### Fixed

- Fixed a bug where the delete confirmation did not say which selected records variants use.
- Fixed a bug where Craft's own deletion blockers were left out of the delete confirmation.

## 4.2.1 - 2026-09-22

### Changed

- The delete confirmation now refuses a selection that includes a record variants still use, on Craft 5.10 and later.

### Fixed

- Fixed a bug where deleting variant attributes or options from the index reported success without deleting them.
- Fixed a bug where the “Used by” list on a field set did not link to its attributes.

## 4.2.0 - 2026-09-22

### Added

- Added field sets, each a name, a unique handle, and a pair of field layouts that any number of variant attributes share.
- Added a Field Sets section to the Variant Manager settings screen.
- Added a “Field Set” field to an attribute's sidebar, and a “Field Set” column to the Variant Attributes index.
- Added a menu for creating a new option from the Variant Attributes index.
- Added the ability to delete variant attributes and options from the control panel.
- Added the ability to move an option to another variant attribute.
- Added `fostercommerce\variantmanager\models\FieldSet`, `fostercommerce\variantmanager\services\FieldSets` and `Plugin::getFieldSets()`.

### Changed

- An attribute's fields now come from the field set assigned to it.
- Variant attributes and options are now labeled by their display name throughout the control panel.
- The Variant Attributes index now shows “System Name” as a column by default.
- “Variant Attributes” now comes before “Variants” in the Variant Manager nav.
- A blank `attributePrefix` now fails the import and the export, which previously read every column as an attribute.
- A CSV the import rejects, a settings error, and a stopped variant generation now end their queue job instead of failing it.
- `Csv::import()` and `Csv::saveVariants()` now throw `fostercommerce\variantmanager\errors\ImportDataException` where they threw `RuntimeException`. Catch `ImportDataException`, or its base `yii\base\Exception`.
- Pruning an orphaned attribute no longer removes field layouts from project config.

### Fixed

- Fixed an error that could occur when an inventory column's SKU did not match a saved variant.
- Fixed an error that could occur when a per-site column named an unknown site handle, after the product was saved.
- Fixed an error that could occur when a product or variant failed to save without a validation error.

### Removed

- Removed the per-attribute settings screen at `variant-manager/attributes/<id>/settings`. Choose an attribute's field set on the attribute itself.
- Removed `fostercommerce\variantmanager\services\AttributeConfigs` and `Plugin::getAttributeConfigs()`. Use `Plugin::getFieldSets()`.

## 4.1.1 - 2026-09-21

### Changed

- `AttributeConfigs` is now internal. Modules register attributes and options through `VariantAttributes`.

## 4.1.0 - 2026-09-21

### Added

- Added a “New attribute” button to the Variant Attributes index and to the attribute picker in Variant Maker rows. It starts the attribute on the configured default display type. ([#48](https://github.com/FosterCommerce/variant-manager/issues/48))
- Added a “New option” button to the option picker in Variant Maker rows. ([#48](https://github.com/FosterCommerce/variant-manager/issues/48))
- Added a “Load attributes from existing variants” button to the Variant Maker.
- Added an editable “System Name” to the attribute and option create screens.
- Added a “Settings” item to the Variant Manager nav, for admins.
- Added a list of the `{Attribute Name}` tokens available in the Variant Maker title and SKU formats.
- Added a placeholder on the Variant Maker title and SKU fields showing the format that reproduces the default.
- Added a validation error when two attributes, or two options under one attribute, share a system name.
- Added `Plugin::getCsv()`.
- Added `VariantMaker::defaultFormats()`.
- Added `AttributeConfigs::getAllLayouts()`.
- Added `fostercommerce\variantmanager\helpers\PermissionHelper`.

### Changed

- Variant Manager now requires Craft Commerce 5.7.0 or later.
- Importing, the Variant Maker, “Bulk edit field”, the “Variant Attributes” section, the orphan prune, and the backfill now check Commerce's `commerce-saveProductType` permission.
- `variant-manager:manage` now gates only clearing the activity log.
- Attribute field layouts are now keyed on the attribute's UID in project config, rather than on its name.
- The default SKU format now starts from the product slug rather than the default variant's SKU.
- A typed SKU format now collapses spaces and dash runs in each token's value, the way a blank format does.
- Generating now fails when the product type has no Variant Attributes field, rather than writing variants with no attributes.
- Generating with no options picked now reports that no combination was built.
- The Variant Maker no longer prefills its rows from a product's existing variants. Use “Load attributes from existing variants”.
- “Generate variants” is now disabled while the product has unsaved changes.
- Renamed `VariantMaker::attributesInUse()` to `rowsFromVariants()`.
- `VariantMaker::settingsRows()` no longer takes a product argument.
- `AttributeConfigs::getFieldLayout()`, `getOptionFieldLayout()`, and `remove()` now take an attribute UID rather than a name key, and `save()` now takes the attribute element.

### Removed

- Removed `variant-manager:import`. Grant Commerce's `commerce-saveProductType` for importing.
- Removed `variant-manager:manage-attributes`. Commerce's `commerce-saveProductType` gates the “Variant Attributes” section.
- Removed `AttributeConfigs::getAllAttributeLayouts()` and `getAllOptionLayouts()`. Use `getAllLayouts()` instead.

### Fixed

- Fixed a bug where the Variant Maker tab was unavailable to everyone but admins.
- Fixed a bug where an attribute whose name contained a period lost its field layouts during garbage collection.
- Fixed an error that occurred when exporting or importing a product whose type has no field for a mapped handle.
- Fixed a bug where the Variant Maker did not store attribute pairs on the variants it generated. ([#49](https://github.com/FosterCommerce/variant-manager/issues/49))
- Fixed a bug where “Replace all variants” reported “Another row builds this same SKU” for a variant the same run was deleting. ([#49](https://github.com/FosterCommerce/variant-manager/issues/49))
- Fixed a bug where prefilled Variant Maker rows stopped a product from being saved. ([#50](https://github.com/FosterCommerce/variant-manager/issues/50))

## 4.0.3 - 2026-09-19

### Changed

- Upload Product, Export Product, Export Variant Data, Bulk edit field, and Clear activity logs now appear only for users with the matching permission.
- Raised the `league/csv` requirement to `^9.27`.

### Fixed

- Fixed an error that occurred during garbage collection when `activityLogRetention` was set to `null`.
- Fixed a bug where Date, Money, Assets, and Entries columns imported as plain text on stores with more than one product type.
- Fixed a bug where importing two SKUs that differ only by leading zeros deleted one of the variants.
- Fixed a bug where a disabled variant lost its per-site prices and inventory levels on import.
- Fixed an error that occurred when reimporting an export of a product with a disabled variant.
- Fixed a bug where “Replace all variants” left a disabled variant on the product.
- Fixed an error that occurred when exporting a product with a disabled variant.
- Fixed an error that could occur when exporting a product whose variants store different attributes.
- Fixed a bug where the export wrote a variant's attribute value under another attribute's column.
- Fixed a bug where “Bulk edit field” appeared on the Variants index when no configured handle matched a field on a variant.
- Fixed a bug where a SKU already used by a disabled variant on another product was not reported.
- Fixed an issue where an unreadable zip reported that the import had been queued.
- Fixed an issue where a column missing its `[siteHandle]` or `[location]` suffix failed with an unrelated message.
- Fixed an issue where uploading a filename whose ID prefix did not match a product reported a generic server error.

## 4.0.2 - 2026-09-18

### Fixed

- Fixed a failed import keeping the product it created, which blocked re-uploading the same CSV.
- Fixed a failed import losing an existing product's variants.

## 4.0.1 - 2026-09-15

### Fixed

- Fixed an error that occurred when updating to 4.0.0.

## 4.0.0 - 2026-09-15

> {tip} This release removes the `VariantAttributeOption` element type. See [upgrading to 4.x](./docs/upgrade.md) before updating.

### Added

- Added the Variant Maker, which builds a product's variants from the attributes and options you pick, with a preview of what generating would change.
- Added a “Variant Maker Product Types” setting, for choosing which product types offer the Variant Maker. No product type offers it by default.
- Added a “SKU Partial” and a “Price Modifier” to each attribute option, which the Variant Maker assembles into a generated variant's SKU and price.
- Added a `variant-manager/variant-maker/plan` command, for previewing a plan from the command line.
- Added drag ordering to the “Variant Attributes” listing, for arranging an attribute's options.
- Added a `resave/variant-attributes` command, for re-saving attributes and options and rewriting their search keywords.

### Changed

- Nested attribute options under their attribute in a single “Variant Attributes” listing, replacing the separate “Attribute Options” section.
- Renamed the read-only “CSV Name” and “CSV Value” labels to “System Name”, and the Title field on an attribute or option to “Display Name”.
- Labeled an attribute or option by its system name, followed by its display name in brackets where the two differ, and made both searchable.
- Moved attribute registration from the end of a CSV import to each variant save, so a failed import can now leave registry rows that the orphan prune clears.

### Fixed

- Fixed a bug where attribute values written outside the control panel stayed unregistered until the backfill ran.

### Removed

- Removed the `VariantAttributeOption` element type; an option is now a `VariantAttribute` with an `attributeId`, and its value is `name` rather than `value`.

## 3.0.0 - 2026-09-11

> {tip} Run `./craft variant-manager/attributes/backfill` to take advantage of new features.

### Added

- Added Variant Attribute and Attribute Option elements for the names and values your variants store, listed under “Variant Attributes” and “Attribute Options”.
- Added a display type per attribute, set on the attribute itself, and a field layout for the attribute and one for its options, set at “Settings” -> “Plugins” -> “Variant Manager” and stored in project config.
- Added element chips to the Variant Attributes field, which open an attribute or option in a slideout.
- Added a “Variant Attribute: {name}” filter for each attribute, on variant and product listings.
- Added a “Variant Attributes” utility, plus `variant-manager/attributes/backfill` and `variant-manager/attributes/orphans` commands, for populating and pruning the registry.
- Added the `variant-manager:manage-attributes` permission.
- Added `craft.variantManager.getAttributeRegistry()`, which pairs a product's attribute names and values with their elements.
- Added support for showing a variant's attribute values in its card and as an element index column.
- Added a “Bulk edit field” action to the Variants index, configured with `bulkEditableVariantFields`.
- Added `defaultVariantTableAttributes`, for extra default columns on the Variants index.
- Added an “Available Display Types” setting, at “Settings” -> “Plugins” -> “Variant Manager”, which narrows the display types an attribute can be set to. It can also be set with `availableDisplayTypes` in `config/variant-manager.php`.
- Added a “Default Display Type” setting, on the same screen, which is the display type a newly registered attribute is given. It can also be set with `defaultDisplayType`.

### Changed

- Attributes and options can no longer be deleted from the control panel. Use “Prune orphans”, which removes only the rows no variant uses.
- The `variant-manager:manage` permission now also gates bulk editing variants.
- A Money column written with thousands separators, such as `1,234.56`, now fails the import instead of being read as a smaller amount.
- `productFieldMap` and `variantFieldMap` now default to the `title`, `slug` and `status` product columns and the standard variant columns, so `config/variant-manager.php` is only needed to change them.

### Fixed

- Fixed a bug where import and export did not write variant columns without a `config/variant-manager.php` file.
- Fixed a bug where an empty `variantFieldMap` entry exported a CSV with no variant columns.
- Fixed the `src/config.php` template mapping `'price' => 'basePrice'`, which named the price column `price[default]` where the rest of the documentation says `basePrice[default]`.
- Fixed a CSV column for a standard variant field the map does not list, such as `enabled` or `isDefault`, failing the import with an unknown field error.
- Fixed a CSV with no `sku` column raising a PHP error instead of reporting the missing column.
- Fixed a renamed product column, such as `'Product Name' => 'title'`, being ignored on import and written twice on export.
- Fixed a bug where the “Export Product” button reported only the HTTP status of a failed export.
- Fixed a bug where importing a Money field could store a cent less than the CSV held, such as `19.99` becoming `19.98`, including on a straight export and reimport.
- Fixed a bug where importing a Money field in a zero-decimal currency, such as JPY, stored an amount 100 times too large.
- Fixed an error that occurred when a Money column held a value that was not a number.
- Fixed a bug where “Upload Product” failed on sites with a `cpTrigger` other than `admin`.

### Removed

- Removed inline editing of attribute values on a variant, along with the `variant-manager/product-variants/save-variant-attributes` action and its route. A value now changes for every variant using it, edited from the option's slideout, or for one variant through a CSV import.

## 2.1.0 - 2026-05-13

- Add optional `status` column for product imports and exports.
- Refactor the Export Product sidebar button.
- Set `promotable` to true by default
- Improved documentation
- Support Date fields

## 2.0.5 - 2026-02-19

- Fix an error that would be thrown when gc runs during a web request

## 2.0.4 - 2026-02-04

- Include a Variant element index view

## 2.0.3 - 2025-12-02

- Fix an issue where custom fields weren't discovered on new variant imports

## 2.0.2 - 2025-11-27

- Add generic support for any relation field other than already supported Assets and Entries fields.

## 2.0.1 - 2025-06-16

- Fix issue where inventory transactions were being created for variants which have inventory tracking disabled.

## 2.0.0 - 2025-06-05

- Release v2 with support for Craft CMS 5+ and Craft Commerce 5+.
