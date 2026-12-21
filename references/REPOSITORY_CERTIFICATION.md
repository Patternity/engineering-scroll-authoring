# Repository certification pilot

Use this module only when the operator explicitly names the experimental
architecture branch and supplies its authenticated trust snapshot. Continue
using the approved Onboarding and current registry on production URLs.

## Consume a certified revision

Discover candidates through GitHub Repository Search using `topic:ngiscroll`.
Resolve the repository's stable numeric ID and owner. Treat topic matches as
untrusted candidates. Inspect `.engiscroll/certificates/<slug>/current.json`
or choose the precise historical envelope named by the source SHA. The
discovery branch can move. Retain the immutable certificate file URL or
a previously verified envelope for reproducible use.

Use the independently provisioned trust-root file. From a trusted v3
platform checkout, run:

```sh
npx tsx scripts/v3/cli.ts consume REPOSITORY_ID OWNER_ID CERTIFICATE_JSON PINNED_ROOT_JSON online CACHE_DIRECTORY
```

Supply the pinned certificate envelope, not a mutable branch link. The
`online` argument retrieves the signed checkpoint from the URL provisioned
with the root. A signed checkpoint file can be supplied explicitly, and `-`
uses the authenticated local checkpoint in offline mode. The consumer
records its highest accepted sequence, validates issuer scope and
revocations, and verifies the complete source inventory before returning
the skill path. Use the same cache directory to reuse a verified revision.
Report offline checkpoint freshness as unknown relative to the network.
Apply [Execution](EXECUTION.md) within the operator's scope.

## Prepare a new or updated release

Use [Authoring](AUTHORING.md) and validate the source-only package. Sign
the exact source commit with the authorized author's OpenPGP credentials.
Use a repository that the user authorizes for publication. When the pilot is authorized, open the repository certification Issue with
the repository and owner IDs, full SHA and package root. A maintainer's
decision binds these inputs to the signer and review level. The Agent Only
automated path requires a current portable delegation and a clean source
screening; it does not supply independent review.

After an authorized issuer returns the envelope, confirm its revision and
inventory, then place it in the source repository's certificate slot.
Update `current.json` and keep the same envelope as `<revision>.json`.
Use the verified platform `install` command with the worktree root and
fresh signed trust. Choose `history` for historical revisions or
`current` to update the discoverable slot. Review, sign and push the
certificate commit separately within the granted write scope. The source
commit remains unchanged. Preserve all
prior immutable revisions and use the exact revision in feedback and
[project attribution](ATTRIBUTION.md).
