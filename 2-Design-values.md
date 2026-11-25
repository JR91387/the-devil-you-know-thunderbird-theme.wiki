# Design values

Every color, size and font is defined once, in a block at the top of `theme.css`.

## Palette

![Light and dark palette](images/palette.svg)

Light and dark share names. Only the values differ.

## Sizes and fonts

**Shape.** Corners are 4px. The blue bar on the selected message is 3px.

**Font.** One stack for the whole window:

```css
--dyk-font: "Segoe UI Variable Text", "Segoe UI", Selawik, system-ui, -apple-system, sans-serif;
```

Segoe UI is used where it is installed. Selawik is the open-source look-alike. If neither is there, the system font is used. The theme can't ship a font file, so this list is the whole mechanism.

## Where values live

The `--dyk-` block is the only place a color is written. Each value uses `light-dark()`: the first color is for light mode, the second for dark mode.

```css
:root {
  --dyk-pane:   light-dark(#FFFFFF, #292929);
  --dyk-accent: light-dark(#0F6CBD, #62ABF5);
}
```

Section 2 of the file then points Thunderbird's own variables at these values. Setting variables, not selectors, keeps the theme working when Thunderbird changes its markup.

| Value | Thunderbird variables it feeds |
|---|---|
| `--dyk-pane` | `--layout-background-0`, `--tree-view-bg`, `--tree-card-background`, `--search-bar-background`, `--input-background-color`, `--panel-background-color` |
| `--dyk-pane-alt` | `--layout-background-1`, `--sidebar-background` |
| `--dyk-frame` | `--layout-background-4`, `--toolbar-background-color`, `--tabs-toolbar-background-color` |
| `--dyk-hover` | `--layout-background-2`, `--toolbar-button-hover-background-color`, `--tree-card-background-current` |
| `--dyk-ink` | `--layout-color-0`, `--tree-view-color`, `--toolbar-text-color`, `--sidebar-text-color` |
| `--dyk-ink-2` | `--layout-color-2`, `--folderpane-total-count-text`, `--folder-color-*` |
| `--dyk-border` | `--layout-border-0`, `--sidebar-border-color`, `--panel-border-color` |
| `--dyk-accent` | `--tabline-color`, `--unread-color`, `--folderpane-unread-count-text` |
| `--dyk-accent-fill` | `--color-accent-primary`, `--button-primary-background-color` |
| `--dyk-selected` | `--tree-card-background-selected`, `--list-container-background-selected` |
| `--dyk-selected-2` | `--tree-card-background-selected-current`, `--selected-item-color`, `--spaces-button-active-bg-color` |

A test checks that every `--dyk-` value used in the file is defined, and that text and background pairs keep at least 4.5:1 contrast. See [[Build and test|4-Build-and-test]].
