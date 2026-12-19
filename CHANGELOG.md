# Changelog

Newest first. Consumers vendor a tagged release (`vX.Y.Z`) and declare it in their pyproject.

## 1.11.0

g-ui-preact targets Preact 11 (peer `preact ^11.0.0`, with `@preact/signals` 2.11.4 or later where an app uses signals). The kit's source is unchanged: it already sets styles as strings, puts refs on DOM elements only and uses no `defaultProps`, which are the Preact 11 changes that bite. Re-vendor, and move the app's own Preact pin to 11 in the same change.

## 1.10.1

The "optional" hint on a field label (`.label .optional`) takes `--text-secondary` instead of `--text-placeholder`, so it clears AA as text in both themes (it measured 3.3:1 light and 3.46:1 dark). Re-vendor to pick it up; no markup changes.

## 1.10.0

The slider thumb sits centred on its rail under a coarse pointer. A saved dark theme is restored on pages whose html defaults to light. Under reduced motion each loop runs once, so the spinner no longer strobes. The phone dock material is denser, so the page under it reads as a tint. Re-vendor to pick these up; no markup changes.

## 1.9.0

The phone feels native: a quick Go sheet listing every place, a touch-down dock and an iOS layer inside the iPhone shell (`html[data-gshell]`). The g-admin bar docks in a slot the host declares instead of over the page.

## 1.8.0

Adds the Dock, the rail's phone form, with Go as the palette of every place. The rail's nav list scrolls between brand and foot. Dialog and toast exits ease out so the roll-up is seen.

## 1.7.0

Adds g-ui-preact, the shared app shell kit (kit.css, Preact pieces, `scripts/vendor-preact.mjs`), with a collapsible nested rail, a 48px top bar, page and section heads, scrolling tabs and the shared cursor. Adds g-ui-swift, the SwiftUI layer. Dialogs and toasts reveal behind a moving mask and play their exits.

## 1.6.0

Adds g-brand, the g mark and app icon; `vendor.mjs` now copies it into `brand/`.

## 1.5.0

First release under the g-design name: tokens, the framework-free g-ui layer (`g.css`, `g-ui.js`), the g-admin overlay, fonts and `scripts/vendor.mjs`.
