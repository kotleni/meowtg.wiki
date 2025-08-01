By default MeowTG contains only one plugin - `pkg.ts`,<br>
 to manage plugins using our public repository.

Usage: `.pkg [stats|search|list|remove|install] [query|nothing]`

### Sub-commands descriptions
| Sub-command | Arguments | Description |
|---|---|---|
| stats | - | Show repositories statistics |
| search | `<query>` | Search plugins in repositories |
| list | - | List all installed plugins |
| remove | `<plugin name>` | Remove plugin |
| install | `<plugin name>` | Install plugin from repositories |

### Custom repositories
In project folder (or your docker container workdir) <br>
you can add custom repositories to file `storage/repositories.json`.
Example:
```
[
  { "name" :  "official", "url" :  "https://raw.githubusercontent.com/kotleni/meowtg-plugins/refs/heads/main/official/"}
]
```