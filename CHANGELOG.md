# Changelog

All notable changes to `kolaybi/numerator` will be documented in this file.

---

### v1.4.4 (2026-12-30)
- **Date Fix**
  - `%YYYY`, `%YY`, `%MM`, `%M`, `%DD` and `%D` now follow the date in Turkey (`Europe/Istanbul`) instead of the application timezone; between 00:00 and 03:00 a number no longer carries the previous day, month or year when the application runs in UTC

### v1.4.3 (2026-11-18)
- **Number Validation Fix**
  - `createNumeratorSequence()` applies the type's `min` / `max` interval only to digit-only numbers; a number that merely looks numeric to PHP (e.g. `4E12026001392240`, read as scientific notation) no longer fails with a `TypeError`
  - A digit-only number beyond the integer range is checked against the interval instead of failing with a `TypeError`

### v1.4.2 (2026-11-17)
- **Counter Fixes**
  - `getNextAvailableNumber()` now lets the database collation decide whether a number is used, matching `hasSequence()` / `hasActiveSequence()`; a manually entered case variant (e.g. `er-7` under `utf8mb4_unicode_ci`) no longer leaves the counter stuck on `ER-7`
  - `createNumeratorSequence()` advances the counter whenever the profile's current number is taken after the save, not only on an exact match
  - `updateNumeratorProfile()` calculates the counter with the new settings, and recalculates it when `prefix`, `suffix`, `format`, `pad_length` or `reuse_if_deleted` change without `start`
  - Profiles stuck on a used number recover on their next settings save that sends `start`

### v1.4.1 (2026-11-05)
- **Laravel 13 Support**
  - Added `^13.0` to the supported `illuminate/*` versions
  - Widened dev dependencies to `orchestra/testbench` `^8.19 || ^9.0 || ^10.0 || ^11.0` and `phpunit/phpunit` `^10.5 || ^11.0 || ^12.0`

### v1.3.2 (2025-07-14)
- **Enhanced Exception Handling**
  - Assigned HTTP response codes to exception classes for better API error handling
  - Improved error responses with appropriate status codes for different exception types

### v1.3.1 (2025-07-10)
- **Internationalization Support**
  - Added Turkish translations for exception messages in Numerator package
  - Enhanced multilingual support for error messaging

### v1.3.0 (2025-07-08)
- **Added Group Support for NumeratorType**
  - Added `group` column to `numerator_types` table for better categorization
  - Enhanced organization and filtering capabilities for numerator types

- **Introduced `reuse_if_deleted` Functionality** 
  - Added `reuse_if_deleted` column to `numerator_profiles` table with configuration support
  - Implemented soft-deleted sequence reuse logic in NumeratorProfileService
  - Enhanced sequence creation and validation to respect reuse policies
  - Fixed critical bug in `getNextAvailableNumber()` method to properly handle deleted sequences

- **Database Schema Improvements**
  - Removed unique constraint from `numerator_sequences` table for more flexible combinations
  - Allows multiple sequences with same formatted number across different contexts

- **Service Layer Enhancements**
  - Refactored NumeratorProfileService to handle active and deleted sequences separately  
  - Added `hasActiveSequence()` and `hasDeletedSequence()` helper methods
  - Improved sequence checking logic with proper `reuse_if_deleted` compliance
  - Optimized `getNextAvailableNumber()` performance with O(1) lookup using `array_flip()`

- **Enhanced Test Coverage**
  - Added comprehensive test coverage for `reuse_if_deleted` functionality
  - Implemented test scenarios for active and deleted sequence handling
  - Added factory helper methods for reuse configuration (`withReuse()`)
  - Achieved 100% test coverage for NumeratorProfileService and NumeratorProfile
  - Created regression tests to prevent future bugs in sequence reuse logic

- **Code Quality Improvements**
  - Eliminated code duplication in sequence validation logic
  - Enhanced code comments and documentation for better maintainability
  - Applied consistent coding standards and optimizations

### v1.2.0 (2025-06-18)
- **Added `is_active` support for NumeratorProfile**
  - Added `is_active` column to `numerator_profiles` table (defaults to false)
  - Added boolean cast for `is_active` field in NumeratorProfile model
  - Implemented `onlyActive` parameter in profile retrieval methods
  - Added `skipActiveCheck` parameter in sequence creation
  - Enhanced NumeratorProfileService with active status filtering
  - Added comprehensive test coverage for active/inactive scenarios

- **Improved Configuration Management**
  - Made configuration values fully environment-driven
  - Removed hardcoded defaults in Config::get calls across migrations, models, and factories
  - Updated config and language publish paths to include kolaybi namespace

- **Enhanced Factory Support**
  - Added `withActive()` and `withInactive()` helper methods to NumeratorProfileFactory
  - Implemented configurable default for `is_active` in factory

- **Service Layer Improvements**
  - Added `onlyActive` filtering to `getNumeratorProfiles()`, `findNumeratorProfile()`, `findNumeratorProfileByType()`, and `getCounter()` methods
  - Enhanced `createNumeratorSequence()` with active status validation
  - Expanded Illuminate package version support compatibility

- **Test Coverage Enhancements**
  - Added comprehensive test cases for active/inactive profile scenarios
  - Enhanced factory testing with new helper methods
  - Achieved 100% test coverage for all service classes

- **Development Tools Updates**
  - Updated Laravel Pint from v1.13 to v1.22.1
  - Enhanced pint.json configuration with new code style rules
  - Added modern PHP coding standards and best practices
  - Improved code formatting rules for better consistency

### v1.1.0 (2024-02-13)
- Added suffix and padding for `NumeratorProfile::formattedNumber`
- Added default prefix, suffix, padding and format for `NumeratorType`
- Added format checks 

### v1.0.0 (2024-02-02)
- Initial release

---
