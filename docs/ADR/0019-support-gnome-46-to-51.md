# 0019 - Support GNOME 46-51

Status: Accepted (supersedes [0013](0013-drop-gnome-45-support.md))

## Context

GNOME 51 was released. Positioning and decoration depend on private
`MessageTray` and `Message` members, so the new version must be verified against
its source before it is declared.

## Decision

Add `"51"` to `shell-version`. Verified against gnome-shell tags 51.0 and 51.1:

- `js/ui/messageTray.js`: `MessageTray` changed from
  `GObject.registerClass(...)` to an ES class registered in a static block;
  `MessageTray.prototype` still carries the `bannerAlignment` accessor, the
  `bannerBlocked` setter and `_showNotification()`, and `_bannerBin`, `_banner`
  and `_notification` are still present;
- `js/ui/panel.js` still writes `bannerAlignment` on panel rebuilds and
  `bannerBlocked` for menus on the banner side, which the overrides rely on;
- `Main.panel.statusArea.dateMenu.menu` still emits `open-state-changed`;
- `js/ui/messageList.js`: `Message` became an ES class; `_header` with
  `timeLabel`, `_icon`, `_bodyLabel`, `_useBodyMarkup` and the
  `message-source-icon` style class are unchanged.

GNOME 51 caps a message title at 150 and its body at 850 graphemes in the
`title`/`body` setters. With "body-multiline" on, the extension calls
`_bodyLabel.setMarkup(notification.body)` directly, so the full body is shown,
as on 46-50. This is kept: the option exists to show the whole body.

## Consequences

- The same code base covers 46-51 without per-version branching.
- The verification procedure in [CLAUDE.md](../../CLAUDE.md) must be re-run for
  the next GNOME release.
