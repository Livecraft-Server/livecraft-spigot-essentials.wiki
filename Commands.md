#### Book Module
| Command | Usage | Permission | Console? |
| :--- | :--- | :--- | :--- |
| Create Book | `/lc book create <name>` | `lce.command.modules.book.create` | No |
| Delete Book | `/lc book delete <name>` | `lce.command.modules.book.delete` | Yes |
| Get Book | `/lc book get <name>` | `lce.command.modules.book.get.<name>` | No |
| Open Book | `/lc book open <name>` | `lce.command.modules.book.open.<name>` | No |
| Open Book (Player) | `/lc book open <name> <player>` | `lce.command.modules.book.open.player` | Yes |
| Parse Book (Emotes/Colors/Markdown) | `/lc book parse` | `lce.command.modules.book.parse` | No |
| Preview Book | `/lc book preview` | `lce.command.modules.book.preview` | No |
| Save Book | `/lc book save <name>` | `/lce.command.modules.book.save.<name>` | No |

#### Poke Module
| Command | Usage | Permission | Console? |
| :--- | :--- | :--- | :--- |
| Poke Player | `/lc poke <player>` | `lce.command.modules.poke.player` | Yes |
| Poke Ignore | `/lc poke ignore <player>` | `lce.command.modules.poke.ignore` | No |
| Poke Unignore | `/lc poke unignore <player>` | `lce.command.modules.poke.unignore` | No |


#### Stack Module
| Command | Usage | Permission | Console? |
| :--- | :--- | :--- | :--- |
| Opt out of stack | `/lc stack on\|off` | `lce.command.modules.stack` | No |