# Changelog

All notable changes to this project will be documented in this file.

## 2.0.1 - 2026-12-01

### Fixed

- Filament's `TextInput` now validates `string`: the slug generated from the name is a plain string (`Str::slug()` instead of a `Stringable`), and the verify action prefills `subject_id` as a string. Editing records / verifying requests no longer fails validation.

## 2.0.0 - 2026-11-17

First release of filament-us-privacy-requests, the Filament panel for consumer requests of laravel-us-privacy-requests: access, correct, delete, portability, each state's deadline and extension, and the appeal process (record, extend, decide).

## [Unreleased]
