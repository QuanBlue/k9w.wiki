# Keybindings

A summary. The full reference is [docs/keybindings.md](https://github.com/QuanBlue/k9w/blob/master/docs/keybindings.md); in the app, `?` shows the keys of the current view.

Keys do not fire while the focus is in a text field, the terminal or the YAML editor.

## Move and navigate

| Key | Action |
|---|---|
| `j` `k` `↓` `↑` | Down / up |
| `g` / `G` | Top / bottom |
| `Ctrl-f` / `Ctrl-b` | Page down / up |
| `Enter` / `Esc` | Drill down / go back |
| `:` | Command bar |
| `/` | Filter |
| `?` | Help |
| `!` | Cluster diagnostic |

## Resource lists

| Key | Action |
|---|---|
| `d` `y` | Describe / YAML |
| `l` `p` | Logs / previous logs |
| `Shift-l` | Logs of all containers of a pod |
| `s` | Shell (pods, containers) |
| `Shift-f` | Port forward |
| `Shift-j` | Jump to the owner |
| `Shift-x` | XRay of a workload |
| `Shift-b` | Bookmark the list (`:bm`) |
| `w` | Wide columns |
| `N` `A` `S` `R` `T` | Sort by Name, Age, Status, Ready, Restarts |
| `Shift-c` `Shift-m` | Sort by CPU / memory |
| `0`-`9` | Namespace shortcuts (`0` is all) |
| `Space` `Ctrl-a` `Ctrl-\` | Mark a row / all shown / clear |
| `a` | Assistant (when on) |

## Filters

| After `/` | Shows |
|---|---|
| `web` | Rows holding `web` (case ignored) |
| `!web` | Rows without it |
| `^(web\|db)` | Regular expression |
| `-l app=web,tier!=db` | Label selector, applied by the cluster |
| `-f wb7` | Fuzzy name match |

## Write actions

These need `--read-only=false` (Secret keys need `--feature-secret-reveal`), your RBAC, and with login a recent second factor.

| Key | Where | Action |
|---|---|---|
| `e` | List, describe, YAML | Edit the YAML |
| `Ctrl-d` | Lists | Delete (type the name) |
| `Ctrl-k` | Pods | Kill (force delete) |
| `s` | Deployments and other scalables | Scale |
| `r` | Deployments, StatefulSets, DaemonSets | Rollout restart |
| `c` / `u` / `r` | Nodes | Cordon / uncordon / drain |
| `i` | Pods and workloads | Set image |
| `t` / `s` | CronJobs | Trigger / suspend or resume |
| `h` | Workloads | Rollout history (a read); `r` there rolls back |
| `x` | Secrets | Decode |

The editor is vim: it opens in normal mode; `:w` applies, `:wq` applies and leaves, `:q` leaves, `Ctrl-s` applies and goes back.

## Logs

| Key | Action |
|---|---|
| `0` | Last 200 lines |
| `1` | From the start |
| `2`-`6` | Last 1m, 5m, 15m, 30m, 1h |
| `s` `t` `w` | Autoscroll, timestamps, wrap |
| `f` | Full screen |
| `c` / `Ctrl-s` | Copy / save |
| `Shift-c` / `m` | Clear / mark |

## Shell

All keys go to the container. `Ctrl-Shift-X` closes the shell.

## Helm releases (`:helm`)

| Key | Action |
|---|---|
| `r` | History (there, `r` rolls back) |
| `y` / `d` | Manifest / notes |
| `v` | Values (needs Secret reveal) |
| `Ctrl-d` | Uninstall |

## Command bar

| Command | Opens |
|---|---|
| `:<resource> [ns]` | Any resource, CRDs included (`:pods`, `:deploy kube-system`) |
| `:ns` `:ctx` | Namespaces, clusters |
| `:overview` `:pulses` | Overview, Pulses dashboard |
| `:helm` `:xray` `:rbac` `:can-i` | Helm, XRay, RBAC rules, your rights |
| `:pf` `:bm` | Port forwards, bookmarks |
| `:ai` `:aikeys` | Assistant, your API keys |
| `:admin` `:users` `:audit` `:backup` | Admin console |
| `:theme [name]` | 43 themes (default: k9s dark; `:theme auto` follows the OS) |
| `:passwd` `:passkeys` `:sessions` `:logout` | Your account |
| `:guide` `:about` | User guide, version |

## Differences from k9s

| k9w | Reason |
|---|---|
| `w` for wide columns | Browsers use `Ctrl-w` to close the tab |
| `:q` does not quit | A page cannot close its own tab |
| `Ctrl-a` marks all rows | There is no aliases view |
| `Shift-f` makes a link | A browser cannot listen on a port; for TCP run `k9w port-forward` |
| `:ctx` lists clusters added by an admin | Not your local kubeconfig contexts |
