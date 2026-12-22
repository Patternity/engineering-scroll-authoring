# Acquire, reuse and update locally

Use an operator-controlled absolute `ENGISCROLLS_HOME`. Defaults are `~/.engiscrolls/` on Linux and macOS and `%LOCALAPPDATA%\EngiScrolls\` on Windows. The official client keeps:

```text
preferences.json
trust-v31/                                   last accepted trust snapshot
state/v31/REPOSITORY_ID/ROOT_KEY/latest.json newest accepted certificate
packages/v31/REPOSITORY_ID/ROOT_KEY/REVISION/ verified package files
```

From a reviewed, signed checkout of [Patternity/engiscrolls](https://github.com/Patternity/engiscrolls), install locked dependencies with `npm ci --ignore-scripts`, then run the command from **Copy for Agent**:

```sh
npx tsx scripts/v31/cli.ts consume REPOSITORY_ID PACKAGE_ROOT CERTIFICATE_COMMIT CERTIFICATE_SHA256
npx tsx scripts/v31/cli.ts consume 1496461643 . latest   # current EngiScroll Onboarding
```

The client authenticates fresh trust, verifies the certificate, downloads the source archive of the certified revision once and installs only files that match the signed inventory. Later runs reuse verified files without downloading. A certificate older than one already accepted is refused unless the command pins it explicitly; the result then reports it as historical. Offline (`--offline`), the client verifies the cached files again and reports freshness as of the last snapshot; an expired snapshot never authorizes a new installation. A failed integrity check needs intervention. Avoid broad filesystem scans and runtime-specific global installation.
