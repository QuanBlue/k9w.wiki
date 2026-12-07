# Admin Console

Open it with `:admin` (or the Admin button). It exists in local and in-cluster mode, not in dev mode.

- Members of `k9w:super-admin` see all eight sections.
- A [k9w cluster admin](Users-Roles-and-Access#k9w-cluster-admin) sees Users, Clusters, Statistics and Audit log, limited to its clusters.

Number keys jump between sections, `Tab` moves between the sidebar and the content, `?` lists the keys. Changes need a second-factor verification from the last 5 minutes.

| # | Section | Local mode | In a cluster |
|---|---|---|---|
| 1 | Users | Full, groups included | Users; groups are read-only (from `auth.groups`) |
| 2 | Clusters | Full | Full |
| 3 | Security | Editable | Read-only (chart values) |
| 4 | Server | Editable | Read-only (chart values) |
| 5 | AI | Editable | Editable |
| 6 | Backup | Full | Export and restore; storage settings read-only |
| 7 | Statistics | Full | Full |
| 8 | Audit log | From `audit.jsonl` | From a volume, else recent events in memory |

## 1. Users

Add users (one-time enrollment link), edit groups, disable, reset password or 2FA, sign out, unlock, delete. `i` explains what each group can do. You cannot change your own account here.

## 2. Clusters

The primary cluster (`default`) and remote clusters. Shows status, version, nodes, CPU, memory and latency.

- Add with a pasted kubeconfig, a token or a client certificate. `exec` and `auth-provider` plugins are refused.
- `t` test, `x` access table, `y` RBAC manifest, `m` label and colour.
- Users switch clusters with `:ctx`.
- In a cluster, allow egress to remote API servers with `networkPolicy.egressToClusters`.

## 3. Security

Session timeouts and the `groups` allowlist.

## 4. Server

Feature switches and network settings (`listen`, `external-url`, `trusted-proxies`, `log-level`). In local mode a save restarts k9w in the process. Network changes must be confirmed within 60 seconds or they are rolled back.

Locked out in local mode:

```sh
k9w settings reset --users-file ~/.config/k9w/users.json
```

## 5. AI

Providers, models, shared keys, allowed groups, limits, usage and the Prometheus connection. A configuration saved here replaces the `--ai-config` file until you reset it. See [AI Assistant](AI-Assistant).

## 6. Backup

Export (`e`) and import (`i`) the whole state, and see or run scheduled backups. See [Backup and Restore](Backup-and-Restore).

## 7. Statistics

Charts for 24 hours, 7 or 30 days: assistant questions, tokens and estimated cost, turn times and errors, logins, active sessions, audited actions, refused requests and time of use per user. Only counts and durations are kept, never text, for 90 days.

## 8. Audit log

Filter by user, action and outcome; search; `Enter` shows an event in full. The log always goes to standard output too. Without a volume, a pod keeps only the latest 5000 events in memory, and with several replicas you see the events of the one that answered.

![Audit log](https://raw.githubusercontent.com/QuanBlue/k9w/master/site/img/audit.webp)
