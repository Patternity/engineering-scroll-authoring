# Acquire, reuse and update locally

Use an operator-controlled absolute ENGISCROLLS_HOME. Defaults are ~/.engiscrolls/ on Linux and macOS and %LOCALAPPDATA%\EngiScrolls\ on Windows. The layout below is shared across compatible runtimes.

```text
preferences.json
packages/OWNER_ID/SLUG/FULL_REVISION/
state/onboarding.json
state/resolutions/OWNER_ID/SLUG/FULL_REVISION.json
```

Consult [the standalone bootstrap guide](https://patternity.github.io/engiscrolls/specification/2.0.0/onboarding.md) for staging and metadata. Resolve the current approved Onboarding on a new online task. Compare its requested revision with the local verified package. Verify the exact file set and hashes against the trusted inventory, then reuse without downloading the archive. Stage missing packages in a temporary directory, verify, and promote only complete verified contents. Persist revision metadata and update the Onboarding pointer only after success.

Keep previous revisions, preferences and the target's originally selected revision intact. For an offline task use an explicitly pinned package or the last approved local Onboarding when appropriate, and report unknown update freshness. A failed integrity check needs intervention. Avoid broad filesystem scans and runtime-specific global installation.
