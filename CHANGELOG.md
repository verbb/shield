# Changelog

## Unreleased

### Fixed
- Fixed code that’s deprecated in PHP 8.4 and later.

## 4.1.1 - 2026-12-28

### Changed
- Updated Plugin Kit to 2.6.2.

### Fixed
- Fixed submissions with a blank name, email or content not being logged when submission logging is turned on.

## 4.1.0 - 2026-11-24

### Changed
- The Logs page now explains what to do when no Akismet API key is set or submission logging is turned off, instead of showing an empty log.
- Shield’s control panel assets are now built with Vite.

### Fixed
- Fixed the Logs page saying no spam submissions were logged when submission logging was turned off.

## 4.0.12 - 2026-11-05

### Fixed
- Fixed the Akismet `blog` value being sent as the relative request URL, instead of the site URL.

## 4.0.11 - 2026-11-01

### Fixed
- Fixed deleting a log that could not be found showing a success message, or throwing an error when no log ID was provided.
- Fixed a success message showing when deleting a log or clearing all logs failed.

## 4.0.10 - 2026-10-15

### Changed
- Updated Craft API usage to avoid deprecated calls.

## 4.0.9 - 2026-10-05

### Fixed
- Fixed a low-severity sensitive data logging vulnerability.
- Fixed a low-severity business logic bypass vulnerability.

## 4.0.8 - 2026-10-02

### Changed
- Updated the required version of `verbb/base` to 3.0.19.

### Fixed
- Improved Akismet request reliability when the service is slow or unavailable.
- Fixed a low-severity IP spoofing vulnerability.
- Fixed a low-severity authorization vulnerability.

## 4.0.7 - 2026-09-30

### Fixed
- Fixed a moderate-severity external service transport vulnerability.

## 4.0.6 - 2026-09-23

### Changed
- Resolve spam-check field tokens from submitted data without evaluating Twig. ([GHSA-gmg8-h9wp-gvph](https://github.com/verbb/shield/security/advisories/GHSA-gmg8-h9wp-gvph))

## 4.0.5 - 2026-09-14

### Changed
- Updated documentation for clearer, more consistent guidance.
- Clarified optional PHP configuration with focused examples and linkable setting details.

## 4.0.4 - 2026-06-05

### Added
- Add support for checking Craft public user registrations for spam.

## 4.0.3 - 2026-01-23

### Changed
- Change error logging to info logging for data.

## 4.0.2 - 2024-10-09

### Changed
- Update English translations.

### Fixed
- Fix an error when logging spam.
- Fix breadcrumb links.

## 4.0.1 - 2024-10-01

### Fixed
- Fix an error when uninstalling the plugin.

## 4.0.0 - 2024-05-12

### Changed
- Now requires PHP `8.2.0+`.
- Now requires Craft `5.0.0+`.

## 3.0.3 - 2024-10-09

### Changed
- Update English translations.

### Fixed
- Fix an error when logging spam.
- Fix breadcrumb links.

## 3.0.2 - 2023-05-27

### Fixed
- Fix `content` property when saving logs.

## 3.0.1 - 2022-09-08

### Fixed
- Fix an error when logging submissions due to typo.

## 3.0.0 - 2022-07-26

### Changed
- Now requires PHP `8.0.2+`.
- Now requires Craft `4.0.0+`.
- Renamed `verbb\shield\records\LogRecord` to `verbb\shield\records\Log`.
- Renamed `verbb\shield\service\LogsService` to `verbb\shield\service\Logs`.
- Renamed `verbb\shield\service\ShieldService` to `verbb\shield\service\Service`.

## 2.0.1 - 2022-09-08

### Fixed
- Fix an error when logging submissions due to typo.

## 2.0.0 - 2022-07-26

> {note} The plugin’s package name has changed to `verbb/shield`. Shield will need be updated to 2.0 from a terminal, by running `composer require verbb/shield && composer remove selvinortiz/shield`.

### Changed
- Migration to `verbb/shield`.
- Now requires Craft 3.7+.

## 1.0.4 - 2019-01-18

### Fixed
- Fixed issue where deleting log would simply reload the page
- Fixed issue where deleting all logs did nothing

### Updated
- Updated user agent string that is sent to the Akismet service
- Updated example `config.php` to include Akismet API Key via `.env`

### Removed
- Removed todos related to implementation fo Sprout Forms and Verbb Comments

## 1.0.3 - 2019-01-05

### Fixed
- Fixed issue where forwards slash in the icon svg id broke settings page

## 1.0.2 - 2019-01-05

### Fixed
- Fixed issue where icons where not saved properly

## 1.0.1 - 2019-01-05

### Updated
- Updated branding, docs, and prepped for commercial release

## 1.0.0 - 2018-08-25

### Added
- Added initial release
