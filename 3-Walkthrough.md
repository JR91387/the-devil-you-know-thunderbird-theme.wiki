# Walkthrough

Each area below shows what the rules in section 3 of `theme.css` do. Section 3 holds only what variables can't reach. Each rule is safe to lose: if Thunderbird renames the element, that part falls back to default.

Before, Thunderbird's default look:

![Default Thunderbird inbox](images/default-thunderbird-inbox-light.png)

## Folder pane

After:

![Inbox with the theme](images/the-devil-you-know-thunderbird-theme-inbox-light-jerry-reinitz-software-engineer.png)

The "New Message" button is the one filled accent button. It has no variable of its own, so it is selected by id. `!important` is needed because Thunderbird's own button rules are more specific.

```css
#folderPaneWriteMessage {
  background-color: var(--dyk-accent-fill) !important;
  color: var(--dyk-on-accent) !important;
  border-radius: var(--dyk-radius) !important;
}
```

The selected folder gets a pale blue band, a darker one while the tree has focus:

```css
#folderTree li.selected > .container {
  background-color: var(--dyk-selected) !important;
}
#folderTree:focus-within li.selected > .container {
  background-color: var(--dyk-selected-2) !important;
}
```

## Message list

Cards get thin dividers instead of floating boxes:

```css
#threadTree .card-layout .card-container {
  border: 0 !important;
  border-bottom: 1px solid var(--dyk-border) !important;
  border-radius: 0 !important;
  background-color: var(--dyk-pane) !important;
}
```

Thunderbird 140 sets card colors on each row state (hover, current, selected). A variable on `:root` is not enough there, so the states are set directly. Newer versions also pick them up from the variables in section 2.

```css
#threadTree .card-layout.selected .card-container {
  background-color: var(--dyk-selected) !important;
  box-shadow: inset var(--dyk-edge) 0 0 var(--dyk-accent) !important;
}
#threadTree:focus-within .card-layout.selected .card-container {
  background-color: var(--dyk-selected-2) !important;
}
```

The inset shadow draws the blue bar on the left edge. Unread mail is marked by a data attribute on the row, so the rule matches that:

```css
#threadTree tr[data-properties~="unread"] .subject {
  color: var(--dyk-accent);
}
```

## Message header

![Message view with the theme](images/the-devil-you-know-thunderbird-theme-message-light-jerry-reinitz-software-engineer.png)

The header lives in `about:message`, which the stylesheet reaches. It sits on the pane color with one divider under it. The header buttons are flat until hovered.

```css
#messageHeader {
  background-color: var(--dyk-pane) !important;
  border-bottom: 1px solid var(--dyk-border) !important;
}
.message-header-view-button {
  background-color: transparent !important;
  border-color: transparent !important;
}
.message-header-view-button:hover {
  background-color: var(--dyk-hover) !important;
}
```

## Compose window

![Compose window with the theme](images/the-devil-you-know-thunderbird-theme-compose-light-jerry-reinitz-software-engineer.png)

The compose window has no rules of its own. It gets the frame, toolbar, input and button colors from the manifest and the variables. The text you type in the editor is not themed. That needs an add-on (see [[How it works|1-How-it-works]]).
