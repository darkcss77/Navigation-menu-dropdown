# Popover Nav Dropdown

A clean, seamless header navigation with a dropdown menu — built entirely 
with native HTML and CSS, no JavaScript required.

This project demonstrates two modern web platform features working together:

- **[Popover API](https://developer.mozilla.org/en-US/docs/Web/API/Popover_API)** 
  (`popover`, `popovertarget`) — handles show/hide, outside-click 
  dismissal, and Escape-to-close, all declaratively.
- **[CSS Anchor Positioning](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_anchor_positioning)** 
  (`anchor-name`, `position-anchor`, `anchor()`) — snaps the dropdown 
  directly under its trigger button without a single line of positioning JS.

Also includes a smooth open/close transition via `@starting-style`, and a 
caret icon that flips state using `:has()` — again, no JS.

## Browser support
Anchor positioning currently works in Chrome/Edge (125+). Firefox and 
Safari will still open the dropdown correctly, just without the anchored 
positioning (it falls back to the popover's default centered placement).

## Preview
600px header, centered on the page, with Home / Service / About / Contact 
nav items. Service opens a 3-item dropdown.
