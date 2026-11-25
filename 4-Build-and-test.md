# Build and test

```mermaid
flowchart TD
    A["Edit theme/"] --> B["npm test: build plus 9 checks"]
    B --> C["npm run lint"]
    C --> D["Install dist xpi in Thunderbird"]
    D --> E["Check light and dark"]
    E --> F["Release"]
    F --> G["ATN package: no update_url, strict_max_version"]
    F --> H["Self-hosted package: update_url and updates.json"]
```

## Build

`npm test` builds first, then runs Node's built-in test runner. There are no dependencies to install for it.

```json
"scripts": {
  "build": "bash scripts/build.sh",
  "test": "bash scripts/build.sh >/dev/null && node --test \"tests/*.test.js\"",
  "lint": "npx --yes stylelint@17 \"theme/*.css\""
}
```

The 9 checks cover: required manifest keys; matching light and dark color keys, all valid hex; the author header in `theme.css`; every `--dyk-` value used is defined; no remote URLs or brand names; both packages exist with the expected files; the ATN and self-hosted manifests differ as they should; and text contrast of at least 4.5:1 in light and in dark. `npm run lint` runs stylelint on the CSS.

The build writes two `.xpi` files (zip archives) to `dist/`.

## Install in a test profile

- Add-ons and Themes, gear menu, Install Add-on From File, then pick the `.xpi`.
- Or Debug Add-ons, Load Temporary Add-on, then pick `manifest.json`. A temporary add-on is gone after a restart.

Use a throwaway profile so your own settings stay untouched.

## Check on Thunderbird 140 ESR, current release and Betterbird

Check light and dark on each. Switch the system color scheme to flip between them. We ran 6 checks (3 apps, light and dark) and confirmed the stylesheet loaded in the main window, `about:3pane` and `about:message` on each. See [[Lessons|5-Lessons]] for what differed.

## Release: ATN and self-hosted

The build makes two packages from the same theme. They differ only in the manifest.

| Package | File | Manifest differences |
|---|---|---|
| addons.thunderbird.net (ATN) | `the-devil-you-know-0.1.0-atn.xpi` | no `update_url`; adds `strict_max_version` |
| Self-hosted | `the-devil-you-know-0.1.0.xpi` | keeps `update_url`, which points to `updates.json` |

The reasons are ATN's rules. ATN rejects a package with `update_url`, because it serves updates itself. It also requires a `strict_max_version` for a theme that ships a stylesheet. The self-hosted copy needs `update_url` so installs can find new versions.

```python
gecko.pop("update_url", None)
gecko["strict_max_version"] = max_version
```
