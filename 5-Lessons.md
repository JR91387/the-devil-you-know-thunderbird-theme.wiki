# Lessons

## Thunderbird 140 sets card colors per row state

Setting variables on `:root` was not enough on 140. It sets card colors on each row state (hover, current, selected), so those states are set directly in the stylesheet. See [[Walkthrough|3-Walkthrough]].

## Some variables are not read

We checked which of the 85 variables the theme sets were actually read by each app.

| App | Variables not read |
|---|---|
| Thunderbird 159 | none |
| Thunderbird 140 ESR | `--input-background-color`, `--input-text-color`, `--panel-background-color`, `--panel-text-color`, `--toolbar-background-color`, `--toolbar-text-color` |
| Betterbird | `--input-background-color` |

On 140 and Betterbird, the manifest colors cover toolbars and menus, so the look holds. This is why the theme uses both paths.

## The stylesheet does reach the inner documents

We expected it might stop at the main window. It loads into `about:3pane` and `about:message` as well, on all three apps.

## Betterbird is based on Thunderbird 153 ESR

We planned to test a 140-based Betterbird. Its current release is based on 153 ESR (153.8.0esr-bb14), so we tested that.

## Dark accent needed lightening

The first dark accent, `#479EF5`, was too weak on the selected row. We changed it to `#62ABF5` and darkened the dark selected color to `#183450`. All checked text pairs now reach 4.5:1, and a test keeps it that way.

## Themes can't ship fonts

A theme package can't load font files. The font stack lists Segoe UI and Selawik and falls back to the system font.
