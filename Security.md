# Security

A summary of [docs/security.md](https://github.com/QuanBlue/k9w/blob/master/docs/security.md), which describes the full threat model, every control and its limits.

> k9w can read Secrets and open shells. It is in early development and has had **no independent security review or penetration test**.

## Reporting a vulnerability

Report **privately**; do not open a public issue. Go to the repository's **Security** tab, choose **Report a vulnerability**, and include the affected version or commit, steps to reproduce and the impact. See [SECURITY.md](https://github.com/QuanBlue/k9w/blob/master/SECURITY.md).

Fixes go to the default branch (and `edge`) and the next release; older releases are not patched.

## Safe defaults

| Capability | Default |
|---|---|
| Writes | Off (read-only) |
| Shell | Off |
| Secret values | Masked on the server |
| Port forwarding | Off |
| AI assistant | Off |
| Two-factor | Required when login is on |

## Controls

- **Accounts:** argon2id passwords, TOTP or passkeys, waits after failed sign-ins.
- **Sessions:** sealed `HttpOnly`, `Secure`, `SameSite=Strict` cookies, idle and absolute timeouts.
- **Requests:** CSRF token, exact `Origin` check for the WebSocket, `Host` check, strict Content Security Policy.
- **Step-up:** a fresh second factor for writes, shells, reveals, port forwards and admin changes.
- **Authorisation:** impersonation of one fixed user `k9w:install:<name>` with the groups of the access table; Kubernetes RBAC decides. k9w adds its own refusals (feature flags, protected namespaces).
- **Self-protection:** k9w's own namespace or objects are hidden from non-super-admins; user records carry an integrity MAC.
- **Audit:** logins, writes, reveals, shells, port forwards and admin changes, on standard output.
- **No telemetry.** Besides your API servers, k9w calls only what you configure: AI provider, Prometheus, audit webhook, object storage and kubelets.

## Threat model in brief

Protected against: unauthenticated clients, malicious web pages (CSRF, cross-site WebSocket, DNS rebinding), password guessing and phishing (with passkeys).

Out of scope: a compromised browser or machine, a malicious cluster administrator, a compromised API server or unencrypted etcd, denial of service by many connections, and what a model provider does with the data.

## What you must do

- Put k9w behind TLS, on a **dedicated host**, and set `trustedProxies`.
- Treat the release namespace like `kube-system`: it is a cluster-admin boundary.
- Turn on [encryption at rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/) for Secrets and limit who can read k9w's Secrets.
- Use a strict NetworkPolicy; the default does not restrict egress addresses.
- Enforce Pod Security admission where editors can create pods.
- Do not bind anything to `system:authenticated` that you would not give every k9w user.
- Send the audit log to a store the k9w operator cannot edit.

## Known limits

- Only core `v1` Secrets are masked. ConfigMaps, pod `env` literals, logs and shells show what they hold.
- Whoever has a port-forward link can use that pod port until the forward ends.
- In shared-identity mode, k9w alone enforces roles.
- With `rbac.editorSecrets=all`, only k9w keeps editors from its own Secrets.
- Redaction for the AI assistant is best effort.

## Not verified yet

Production or managed clusters, replicas under load, proxies other than Envoy Gateway, real passkey hardware, real AI providers, scheduled backups against AWS S3, R2 and GCS ([full list](https://github.com/QuanBlue/k9w/blob/master/docs/security.md#not-implemented-or-not-verified-yet)).

## Verify what you run

Images, the chart and the downloadable program are signed with cosign (keyless): [image](https://github.com/QuanBlue/k9w/blob/master/docs/security.md#verify-the-image), [chart](https://github.com/QuanBlue/k9w/blob/master/docs/security.md#verify-the-chart), [program](https://github.com/QuanBlue/k9w/blob/master/docs/security.md#verify-the-program).
