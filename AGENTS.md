# Hello Kitty

Hello Kitty is a Valley theme: strawberry paper and deep cherry, ribbon tabs, Boldins headings and Hello Kitty artwork in Light and Dark.

## Decisions

- Assets use semantic lowercase kebab-case names inside this package.
- Navigation uses explicit active and inactive Files, Search and Bookmarks poses. Each SVG adapts to both Light and Dark, with no mode-specific duplicates. The file bookmark bow stays separate from Bookmarks navigation.
- The theme's Boldins font is scoped: note headings, Files and the footer use it; Search and Bookmarks use it for titles only. Ordinary notes, settings descriptions and long-form body text stay readable; monospace code and explicit user font overrides are preserved. Expose both the area fonts and specific item overrides such as the footer clock.
