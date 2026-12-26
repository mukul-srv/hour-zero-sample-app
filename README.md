# Halcyon Status (sample app)

![A release monitor scans three lockfile snapshots. The first carries a warning triangle.](docs/readme/monitor.svg)

Hour Zero uses this static sample product to compare pinned dependencies across three releases. There’s no service to start.

> [!CAUTION]
> **Never run `npm ci` or `npm install` at `v0.9.0`.** It pins `eslint-config-prettier@8.10.1`, a compromised version removed from npm. On other revisions, use `--ignore-scripts` for any install.

## Inspect without installing

```sh
git diff v0.9.0 v1.0.0 -- package.json package-lock.json
git diff v1.0.0 v1.1.0 -- package.json package-lock.json
node test.mjs
```

The diffs compare snapshots without changing your checkout. The Node.js smoke test reads **only the current checkout**.

```mermaid
flowchart TD
  M[package.json] --> C{Versions match?}
  L[package-lock.json] --> C
  C --> P([Yes: ok])
  C --> F["No: report mismatches<br/>and exit 1"]
  classDef file fill:#102838,color:#e0f7ff,stroke:#68c9ed
  classDef pass fill:#a1f4d9,color:#092735,stroke:#248e80
  classDef fail fill:#ffd092,color:#412407,stroke:#bc7625
  class M,L,C file
  class P pass
  class F fail
```

`ok` means the root version and direct dependency pins agree with the lockfile. It does **not** mean the packages are safe.
