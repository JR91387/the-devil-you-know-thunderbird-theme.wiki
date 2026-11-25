# How it works

A Thunderbird theme is a small package. This one has three files: a manifest, a stylesheet and an icon.

## The pieces

```mermaid
flowchart LR
    M["manifest.json"]
    M -->|"colors and dark_theme"| C["Frame, tabs, toolbars, menus, folder pane"]
    M -->|"theme_experiment.stylesheet"| S["theme.css"]
    S --> W["Main window"]
    S --> T["Folder and message list: about:3pane"]
    S --> V["Message view: about:message"]
```

Two paths paint the window. The manifest colors cover the browser-style parts. The stylesheet covers the mail parts.

## Theme package

**Manifest colors.** The `colors` block sets the frame, tabs, toolbars, search field, menus and sidebar. Light values go under `theme`. Dark values go under `dark_theme`. Thunderbird picks one to match the system setting.

```json
"theme": {
  "colors": {
    "frame": "#F0F0F0",
    "tab_line": "#0F6CBD",
    "toolbar_field_border_focus": "#0F6CBD",
    "popup": "#FFFFFF"
  }
},
"theme_experiment": {
  "stylesheet": "theme.css"
}
```

**Stylesheet.** Plain colors can't style a message list. For that, the manifest points at a CSS file with `theme_experiment`. Thunderbird loads it into the main window and into the two documents inside it: `about:3pane` (folders and message list) and `about:message` (the message view). We checked this on Thunderbird 140 ESR, Thunderbird 159 and Betterbird.

**Package.** The manifest also names the add-on (`id`, `version`), sets `strict_min_version` to 140.0 and points to `icon.svg`.

## What a theme can't reach

- The message body itself and the compose editor text. Changing those needs an add-on.
- Font files. A theme can't load them, so the font list falls back to fonts already on the system.
- Anything inside shadow DOM. From outside, only inherited variables get through.

## Companion add-on

There is none in 0.1.0. This release is the theme alone.

## Falling back to Thunderbird's defaults

Anything the theme doesn't set keeps Thunderbird's default look. If a selector stops matching after an update, that one part goes back to default and nothing else breaks.
