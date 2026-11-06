# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Contents

- [Unreleased](#unreleased)
- [1.0](#10)

## [Unreleased]

### Added

- Position: "Hold for menus on the same side" (off by default) delays new
  banners while a panel menu in the panel box on the banner's side is open, so a
  banner moved to a corner does not overlap a menu such as Quick Settings. See
  ADR [0018](docs/ADR/0018-opt-in-hold-for-same-side-menus.md).

### Changed

- Declare support for GNOME 51 (`shell-version` 46-51), verified against
  gnome-shell 51.0 and 51.1. See ADR
  [0019](docs/ADR/0019-support-gnome-46-to-51.md).

### Fixed

- With default settings, a notification without an image no longer gets an
  empty icon slot that shifted the title and body about 12 px to the right: the
  large icon is shown only when the notification provides one, as in GNOME.

- Do not throw from the `_showNotification` override when it fires stale after
  disable (possible when another extension also wraps `_showNotification`): guard
  `_decorateBanner` against null settings. Previously this threw during screen
  unlock and, landing inside GNOME's `_updateState`, froze the whole message tray
  until relogin. See ADR [0017](docs/ADR/0017-guard-decorate-against-stale-override.md).

## [1.0]

First release. Not yet published to extensions.gnome.org.

### Added

- Position: anchor the notification banner at any corner or edge of the primary
  monitor work area, with configurable horizontal and vertical padding. The
  horizontal position is enforced against GNOME's panel logic, which otherwise
  resets it.
- Content: hide a title that repeats the application name, keep newlines in the
  body, show the banner expanded immediately, and toggle the header timestamp.
- Appearance: toggle the application icon and the large notification icon, and
  override banner width, corner radius and font scale.
- Live position preview: while the preferences window is open, a sample banner
  stays at the configured placement and follows edits, so the position is visible
  as you adjust settings.
- All settings default to GNOME's stock look, so the extension changes nothing
  until configured.
- Supports GNOME Shell 46-50.
