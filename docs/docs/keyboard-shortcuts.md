# Keyboard Shortcuts

All shortcuts are rebindable. To customize them, open **CPT logo → Settings → Global Shortcuts** inside the app, or edit the config file directly — see [Customization](../customization.md).

---

## Command Palette

| Action | Default |
|--------|---------|
| Open or close the command palette | `Ctrl+Q` |

Type part of an action's name, or of a view's or panel's, and press **Enter**. Arrow keys
move through the list, **Esc** closes it.

`Ctrl+Q` no longer reaches the shell, where it resumes output paused with `Ctrl+S`. If you
need it there, give the command palette another key.

---

## Views

| Action | Default |
|--------|---------|
| New View | `Alt+T` |
| Rename Active View | `Alt+R` |
| Close Active View | `Alt+W` |
| Next View / Previous View | `Alt+End` / `Alt+Home` |
| Go to View 1 to 9 | `Alt+1` to `Alt+9` |
| Redistribute Layout | `Ctrl+Shift+Alt+L` |

**Redistribute Layout** equalizes all dock node sizes in the active view, useful after docking many panels unevenly.

---

## Widget Navigation

Move keyboard focus between widgets without using the mouse.

| Action | Default |
|--------|---------|
| Focus Widget Left | `Ctrl+Alt+Home` |
| Focus Widget Right | `Ctrl+Alt+End` |
| Focus Widget Up | `Ctrl+Alt+Page Up` |
| Focus Widget Down | `Ctrl+Alt+Page Down` |

---

## Widget Management

| Action | Default |
|--------|---------|
| Close Focused Widget | `Ctrl+Shift+W` |
| Toggle Fullscreen | `Ctrl+Shift+F` |
| Pin/Unpin Widget *(obsolete)* | `Ctrl+Shift+Alt+P` |
| Move Widget Left | `Ctrl+Shift+Alt+Home` |
| Move Widget Right | `Ctrl+Shift+Alt+End` |
| Move Widget Up | `Ctrl+Shift+Alt+Page Up` |
| Move Widget Down | `Ctrl+Shift+Alt+Page Down` |
| Shrink Widget Width | `Ctrl+Shift+Alt+[` |
| Grow Widget Width | `Ctrl+Shift+Alt+;` |
| Shrink Widget Height | `Ctrl+Shift+Alt+]` |
| Grow Widget Height | `Ctrl+Shift+Alt+'` |

**Pin/Unpin Widget** is obsolete. Pressing it only shows a status-bar message
saying so. The thumbtack button is gone from the tab strip, and a panel pinned
in an earlier version now follows the automatic re-layouts like any other.

---

## Terminal (when a terminal panel is focused)

| Action | Default |
|--------|---------|
| New Tab | `Ctrl+Shift+T` |
| Find in Scrollback | `Ctrl+Shift+F4` |
| Select Tab 1 to 9 | `Ctrl+1` to `Ctrl+9` |
| Close Tab | `Ctrl+Shift+W` |
| Zoom In | `Ctrl+Shift+=` |
| Zoom Out | `Ctrl+Shift+-` |
| Copy Selection | `Ctrl+Shift+C` |
| Paste | `Ctrl+Shift+V` |
| Toggle Workflows Panel | `Ctrl+Shift+1` |

**New Tab** splits within the same terminal widget (a tab bar appears at the bottom of the panel).  
The new tab inherits the current working directory.

### Close dialog (while "... is still running in this terminal" is up)

| Action | Default |
|--------|---------|
| Close Dialog: Keep Running | `K` |
| Close Dialog: End Session | `E` |
| Close Dialog: Cancel | `Escape` |

These are read only while that dialog is open, which is why single keys are safe —
nothing typed at a shell can reach them. Each button shows its current key, and all
three rebind like any other shortcut.

---

## AI Inventory (when the AI Inventory panel is focused)

| Action | Default |
|--------|---------|
| Focus Filter | `F` |
| Toggle Skills | `S` |
| Toggle Agents | `A` |
| Toggle Commands | `C` |
| Toggle Hooks | `H` |
| Toggle MCP Servers | `M` |
| Toggle Instructions | `I` |
| Jump to a group | `Ctrl` + that group's letter |

Each group's letter is the first letter of its label, underlined in the header. Pressed on
its own it collapses or expands the group; held with `Ctrl` it scrolls the group to the top
of the panel without changing whether it is open. The letters are inert while the filter box
has focus, so typing a filter never collapses anything — press `Esc` to leave the box.
