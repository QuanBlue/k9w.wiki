# k9w

**k9s for the web: the keyboard-first k9s workflow for Kubernetes, in a browser tab.**

k9w is one static binary with a Go backend and an embedded SolidJS frontend. You run it on your own machine or inside your cluster. It is read-only by default, Kubernetes RBAC decides what each user can do, and it uses no database, no CDN and no telemetry.

![k9w demo](https://raw.githubusercontent.com/QuanBlue/k9w/master/docs/demo/assets/demo.gif)

## Who it is for

- People who like the k9s workflow (`j`/`k`, `/`, `:`, `Enter`) and want it in a browser. Everything is also clickable.
- Teams that want to open a cluster to people without SSH to a jump host or a kubeconfig on each laptop: users sign in with a password and a second factor.
- Operators who want risky capabilities (writes, shell, Secret reveal, port forwarding, AI) off until they turn them on.

## Status

- **Latest release: v0.1.3** ([changelog](https://github.com/QuanBlue/k9w/blob/master/CHANGELOG.md)). The `edge` image follows `master`.
- **Early development (v0.1).** k9w can read Secrets and open shells, and it has had **no independent security review** or penetration test.
- **In-cluster mode** has been tested on kind only, not on a production or managed cluster. Several replicas are new and not tested under load.
- **The AI assistant** has been tested only against scripted model servers.
- **Not implemented:** OIDC, passwordless sign-in.

Read [Security](Security) before you expose k9w to anyone.

## Screenshots

| Cluster overview | Pods |
|---|---|
| ![Cluster overview](https://raw.githubusercontent.com/QuanBlue/k9w/master/site/img/overview.webp) | ![Pods](https://raw.githubusercontent.com/QuanBlue/k9w/master/site/img/pods.webp) |

| AI assistant (scripted model server) | Admin console: users |
|---|---|
| ![AI assistant](https://raw.githubusercontent.com/QuanBlue/k9w/master/site/img/ai.webp) | ![Users](https://raw.githubusercontent.com/QuanBlue/k9w/master/site/img/admin-users.webp) |

More: [demo and screenshots](https://github.com/QuanBlue/k9w/tree/master/docs/demo) and the [website](https://k9w.dev/).

## Wiki map

| Page | What is in it |
|---|---|
| [Getting Started](Getting-Started) | Try it locally, or the quickest in-cluster install |
| [Installation](Installation) | Helm, Kustomize, images, upgrades, uninstall, Ingress and Gateway |
| [Configuration](Configuration) | The important chart values, flags and environment variables |
| [Users, Roles and Access](Users-Roles-and-Access) | Accounts, 2FA, groups, per-cluster roles |
| [Keybindings](Keybindings) | Keys and commands |
| [AI Assistant](AI-Assistant) | Providers, keys, limits, safety |
| [Admin Console](Admin-Console) | The eight sections of `:admin` |
| [Backup and Restore](Backup-and-Restore) | Encrypted backups, scheduled backups to S3 |
| [Security](Security) | Threat model, controls, reporting a vulnerability |
| [Troubleshooting and FAQ](Troubleshooting-and-FAQ) | Common errors and questions |
| [Development](Development) | Build, test, CI |
| [Releases](Releases) | Versions and how a release is cut |

Inside the app, `:guide` opens the user guide and `?` shows the keys of the current view.

k9w is an independent project. It is inspired by the k9s workflow but is not affiliated with or endorsed by the k9s project. License: Apache-2.0.
