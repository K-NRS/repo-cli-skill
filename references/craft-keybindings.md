# Craft TUI Keybindings

## Commit List (Main View)
| Key | Action |
|-----|--------|
| `j`/`Down` | Move cursor down |
| `k`/`Up` | Move cursor up |
| `Enter` | Open action menu |
| `Space` | Toggle selection (multi-select) |
| `D` | Show diff for current commit |
| `p` | Preview rebase plan |
| `q`/`Esc` | Quit |

## Action Menu
| Key | Action |
|-----|--------|
| `r` | Reword: edit commit message |
| `s` | Split: divide into multiple commits |
| `q` | Squash: merge into another commit |
| `f` | Fixup: squash without message edit |
| `d` | Drop: delete commit |
| `m` | Reorder: move commit position |
| `e` | Edit: stop for manual editing |
| `x` | Reset to Pick (undo action) |
| `Esc` | Cancel |

## Reword Editor
| Key | Action |
|-----|--------|
| `Tab` | AI-generate message from diff |
| `Esc` | Save and return |
| `Enter` | Insert newline |
| `Backspace` | Delete before cursor |
| `Delete` | Delete at cursor |
| `Left`/`Right` | Move cursor |
| `Home`/`End` | Jump to start/end |

## Split View
| Key | Action |
|-----|--------|
| `j`/`Down` | Next hunk |
| `k`/`Up` | Previous hunk |
| `Space` | Toggle hunk into next group |
| `1`-`9` | Assign hunk to group N |
| `g` | Create new group for hunk |
| `n` | Edit group commit message |
| `Enter` | Finalize split |
| `Esc` | Cancel split |

### Split Message Edit (after `n`)
| Key | Action |
|-----|--------|
| `Esc`/`Enter` | Done editing |
| `Backspace` | Delete character |

## Squash Target
| Key | Action |
|-----|--------|
| `j`/`Down` | Move cursor down |
| `k`/`Up` | Move cursor up |
| `Enter` | Confirm squash target |
| `Esc` | Cancel |

## Reorder Mode
| Key | Action |
|-----|--------|
| `J`/`Shift+j` | Move commit down |
| `K`/`Shift+k` | Move commit up |
| `j`/`Down` | Move cursor (no reorder) |
| `k`/`Up` | Move cursor (no reorder) |
| `Esc`/`Enter` | Done reordering |

## Preview
| Key | Action |
|-----|--------|
| `y`/`Enter` | Execute rebase plan |
| `j`/`Down` | Scroll down |
| `k`/`Up` | Scroll up |
| `Esc`/`q` | Cancel |
