# Explore TUI Keybindings

## Global (All Tabs)
| Key | Action |
|-----|--------|
| `q` | Quit |
| `?` | Help overlay |
| `Tab` | Next tab |
| `Shift+Tab` | Previous tab |
| `1`/`2`/`3` | Jump to Summary/History/Branches |
| `/` | Search/filter mode |
| `a` | AI actions menu |
| `A` | Cycle AI provider |
| `x` | Quick actions menu |

## History Tab

### Navigation
| Key | Action |
|-----|--------|
| `j`/`Down` | Move down in commit list |
| `k`/`Up` | Move up in commit list |
| `l`/`Right` | Next detail sub-tab (Files -> Diff -> Blame) |
| `h`/`Left` | Previous detail sub-tab |
| `J`/`PgDn` | Scroll detail down 5 lines |
| `K`/`PgUp` | Scroll detail up 5 lines |
| `}`/`{` | Scroll detail down/up 1 line |

### Filter Syntax
Activate with `/`, then type filter expression:
- `msg:text` - filter by commit message
- `author:name` - filter by author
- `date:YYYY-MM-DD` - filter by date
- `path:src/` - filter by file path
- `diff:pattern` - filter by diff content (git log -S)

Combine: `author:john date:2024-01 path:src/`

### Commit Actions (`x`)
| Key | Action |
|-----|--------|
| `c` | Cherry-pick commit |
| `b` | Create branch from commit |
| `r` | Revert commit |
| `d` | View full diff |
| `y` | Copy commit hash to clipboard |

### AI Actions (`a`)
| Key | Action |
|-----|--------|
| `s` | Summarize commit (1-2 sentences) |
| `e` | Explain changes in detail |
| `f` | Find commits (natural language search) |
| `r` | Range summary (multiple commits) |

## Branches Tab

### Navigation
| Key | Action |
|-----|--------|
| `j`/`Down` | Move down in branch tree |
| `k`/`Up` | Move up in branch tree |
| `l`/`Right` | Next detail sub-tab (Commits -> Info -> Diff) |
| `h`/`Left` | Previous detail sub-tab |
| `J`/`PgDn` | Scroll detail down 5 lines |
| `K`/`PgUp` | Scroll detail up 5 lines |
| `}`/`{` | Scroll detail down/up 1 line |

### Mode Keys
| Key | Action |
|-----|--------|
| `c` | Toggle branch comparison mode |
| `f` | Cycle filter: local -> remote -> all |
| `s` | Cycle sort: name -> date -> activity |

### Branch Actions (`x`)
| Key | Action |
|-----|--------|
| `c` | Checkout branch |
| `n` | Create new branch |
| `m` | Merge into current branch |
| `r` | Rebase onto branch |
| `d` | Delete branch (with safety checks) |
| `y` | Copy branch name to clipboard |

### AI Actions (`a`)
| Key | Action |
|-----|--------|
| `s` | Summarize branch purpose |
| `c` | Compare branches |
| `d` | Deletion advice (safe to delete?) |
| `m` | Merge advice (ready to merge?) |
