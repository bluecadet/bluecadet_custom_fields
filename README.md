# Bluecadet Custom Fields

Custom compound field types used throughout Bluecadet projects.

## Requirements

- Drupal 9.4+ or Drupal 10.0+
- PHP 8.0 or higher

## Versions

### 2.x Branch

- **2.0.x**: Drupal 9/10 support (PHP 8.0+)

### 9.x Branch — outdated, do not use

- Drupal 8 compatibility removed, PHP 8.0 support added; superseded by 2.x

### 8.x Branch — completely outdated, do not use

## Includes

- **Text (formatted, long) with Label** (`text_with_label`) — a long formatted text field that also stores a separate text label alongside the value, with configurable label max length and an option to require the label. Ships with a matching widget (`text_with_label_widget`, a textarea plus label input) and formatter (`text_with_label_formatter`).
- **Multiple Number (floats)** (`float_multiple`) — a single field instance that stores several float values (up to 10, configurable via the `count` setting) as separate database columns. Ships with a matching widget (`number_multiple`, one number input per configured value) and formatter (`number_decimal_multiple`, extending core's numeric decimal formatter).

## Not using Composer

If you are not using composer, you can delete all unneeded files.

- composer.json

## Using Composer

If you are using composer to manage Drupal modules, make sure you add custom
location for this module to be downloaded to. You must add the installer types
line as well as the location for the module.

```json
  ...
  "installer-types": ["custom-drupal-module"],
  "installer-paths": {
    "web/core": ["type:drupal-core"],
    "web/modules/contrib/{$name}": ["type:drupal-module"],
    "web/modules/custom/{$name}": ["type:custom-drupal-module"],
    "web/profiles/contrib/{$name}": ["type:drupal-profile"],
    "web/themes/contrib/{$name}": ["type:drupal-theme"],
    "drush/contrib/{$name}": ["type:drupal-drush"]
  },
  ...
```

## Testing

This module includes automated CI checks that run via GitHub Actions against Drupal 9.4.x-10.1.x on PHP 8.0-8.2 (see `.github/workflows/drupal-tests-and-standards.yml` for the exact PHP/MariaDB matrix).

### Test Plan

#### Automated Checks (GitHub Actions)

The CI pipeline runs the following for each Drupal version:

1. **PHPCS** - Drupal and DrupalPractice coding standards validation
2. **Drupal-Check** - static analysis for deprecated API usage
3. **PHPUnit** - configured to run against the module's `phpunit.xml`

#### Current coverage

No PHPUnit test files exist in this module yet, so the PHPUnit step currently has nothing to run. Coverage today is limited to coding-standards and static-analysis checks.

## Changelog

### 2.x

- PHP 8 compatability
- Drupal 10 compatability

### 9.x-1.0.0

- Remove D8 compatability
- Add php 8.0 compatability

### 8.x-1.0.1

- Updated dependencies so we can use Composer v2

### 8.x-1.0.0

- Initial Compound field. Short Text and long formatted text.

<br>
<br>
<br>

## Proudly developed @ Bluecadet

<p style="background-color: white; padding: 20px">
  <a href="https://www.bluecadet.com/"><img style="max-width: 50%; min-width: 300px; background: white; padding: 20px;" src="https://www.bluecadet.com/wp-content/themes/bluecadet-2018/images/logo/logo-bluecadet-black.svg" alt="Bluecadet"></a>
</p>
