# Users, Roles and Access

Accounts are local to k9w (no OIDC). Every request to the API server is made by impersonation, and Kubernetes RBAC decides. The exception is a remote cluster in [shared identity](#shared-identity) mode.

## Accounts

```sh
kubectl -n k9w exec deploy/k9w -- k9w user add alice --group k9w:super-admin
```

- `add` prints a one-time enrollment link (72 hours, once). The user chooses a password and sets up a second factor.
- Passwords need at least 12 characters; common ones are refused.
- Other commands: `link`, `list`, `passwd`, `disable`, `enable`, `reset-2fa`, `unlock`, `delete`.
- Super-admins can do the same in [Admin console > Users](Admin-Console).

## Two-factor and passkeys

- A second factor is **mandatory**: an authenticator app (TOTP) or a passkey (WebAuthn).
- Passkeys need HTTPS at a host name, or `localhost`. They do not work with an IP address.
- A passkey belongs to its host name. **Changing the host name makes every passkey unusable.**
- 10 recovery codes are shown once. A recovery code signs in but does not count as a step-up.
- Manage passkeys with `:passkeys`, sessions with `:sessions`, password with `:passwd`.
- Writes, shells, Secret reveals and new port forwards need a verification from the last **15 minutes**; admin changes from the last **5 minutes**.

Failed sign-ins make the next attempts wait (1, 5, then 30 minutes from the third failure per name and address). Nothing locks an account for good.

## Built-in groups

| Group | In short |
|---|---|
| `k9w:viewer` | Read most objects, no Secrets, no changes |
| `k9w:editor` | Read, plus change workloads and config where allowed. No Secrets by default, no RBAC |
| `k9w:super-admin` | Administers k9w and, by default, has admin on every cluster |

`k9w:admin` is the old name of `k9w:super-admin` for accounts. In RBAC bindings, `k9w:admin` is still the group impersonated for an admin access row on all namespaces. `system:*` and `kubeadm:*` groups are refused.

## Per-cluster access table

Each cluster has a table (Admin > Clusters, `x`): a user or group, a role, and all or listed namespaces. **An account that no row names has no access to that cluster.**

| Role | What it can do |
|---|---|
| `viewer` | get, list, watch most objects. No Secrets |
| `editor` | viewer plus writes on workloads, pods, services, config maps, claims. No Secrets or RBAC by default |
| `admin` | Everything in those namespaces (all namespaces: cluster-admin) |
| `custom` | Whatever the cluster's bindings for that group allow |
| `cluster-admin` | The **k9w cluster admin** of this cluster (not the Kubernetes ClusterRole) |

A new or migrated viewer or editor row has **no namespace** until you assign some, so those users see nothing yet.

### Applying RBAC

k9w impersonates groups such as `k9w:viewer` or `k9w:ns:<namespace>:<role>`; the cluster needs bindings for them.

1. Press `y` on the cluster row to get the manifest.
2. Apply it with `kubectl apply -f`.
3. Press **Applied**. Until then the console says "RBAC manifest out of date" and new roles do not work.

For namespace rows on the primary cluster of a Helm install, also set `rbac.accessNamespaces`.

## k9w cluster admin

Given by a super-admin, on all namespaces of one cluster. On that cluster only, it:

- has the ClusterRole `admin` except in `kube-system` and protected namespaces, and reads nodes, namespaces and volumes (apply the manifest first);
- adds `viewer` and `editor` rows for single users in listed namespaces;
- creates and manages accounts whose rights are all within its reach;
- renames, labels and tests the cluster;
- sees the Audit log and Statistics of its clusters.

It cannot change settings, AI, backups, groups, or add or delete clusters.

## Console capabilities

| Capability | super-admin | k9w cluster admin | editor / viewer |
|---|---|---|---|
| Open the admin console | yes | yes (4 sections) | no |
| Change any account or group | yes | no | no |
| Add or delete clusters | yes | no | no |
| Security, Server, AI, Backup | yes | no | no |
| Use the assistant (default groups) | yes | no | editor only |

## Editors and Secrets

By default editors cannot read Secrets. The chart value `rbac.editorSecrets` changes it:

| Value | Effect |
|---|---|
| `none` (default) | No |
| `namespaces` | `k9w:editor` reads Secrets in `rbac.namespaces` |
| `all` | Reads Secrets in every namespace |

- Read only (`get`, `list`, `watch`); never a write.
- Values stay masked; `x` reveals them only with `features.secretReveal` and a second factor.
- k9w hides its own Secrets. With `all`, **that is k9w's check, not Kubernetes'**: use it only when people reach the cluster through k9w alone.
- It does not apply to namespace rows of the access table or to remote clusters.
- An editor who can create pods and exec in a namespace can already reach that namespace's Secrets through a pod.

More: [security.md](https://github.com/QuanBlue/k9w/blob/master/docs/security.md#editors-and-secrets).

## Shared identity

A remote cluster whose credentials cannot impersonate is still usable: everyone calls it with the kubeconfig, k9w enforces the roles itself, and roles are capped to what the kubeconfig can do. The cluster's own audit log then cannot tell users apart ([details](https://github.com/QuanBlue/k9w/blob/master/docs/security.md#shared-identity)).

## Checking rights

`:can-i` shows what you may do in a namespace. Super-admins can ask about another account with `--as <user>`.
