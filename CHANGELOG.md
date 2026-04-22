# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-04-22

### Added
- Initial release of FormAutoSave
- Automatic form data saving with debouncing
- Smart restore prompts for saved data
- Visual data comparison feature
- Support for multiple forms on a single page
- Auto-exclusion of password and file input fields
- Custom field exclusion via `data-no-autosave` attribute
- Configurable data expiration (default: 7 days)
- Global or per-form status indicators
- Silent mode for automatic restoration
- localStorage and sessionStorage support
- Public API methods: `getStorageInfo()`, `export()`, `import()`,  `getFormIdentifier()`, `getForm()`, `saveForm()`, `saveAllForms()`,  `clearForm()`, `clearAllForms()`
- Callback hooks: `onSave`, `onRestore`, `onClear`
- Automatic cleanup of expired data
- Form identification via id, name, action, or automatic generation

### Security
- Automatic exclusion of password fields
- Automatic exclusion of file upload fields
- Custom exclusion attribute for sensitive fields

### Documentation
- Comprehensive README with examples
- MIT License
- Contributing guidelines
- Package.json for npm distribution

[1.0.0]: https://github.com/daveherman71/FormAutoSave/releases/tag/v1.0.0
