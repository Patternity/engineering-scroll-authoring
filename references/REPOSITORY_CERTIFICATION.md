# Repository certification pilot

> Compatibility: this module describes publication before EngiScrolls 3.1. New publications follow [Certification](CERTIFICATION.md); they need no registry pull request and no maintainer approval or grant.

Use this module only when the operator explicitly names the experimental
architecture branch and supplies its authenticated trust snapshot. Continue
using the approved Onboarding and current registry on production URLs.

## Consume a certified revision

Take candidates from the published certified catalog, or from the
repositories starred by the Patternity certification account named in the
signed trust snapshot. The GitHub topic `engiscroll` only helps people find
sources. Treat every candidate as untrusted until verified. A star means a
repository is in scope. It does not certify a revision, and removing it does
not revoke a certificate. Resolve the repository's stable numeric ID and
owner. Inspect `.engiscroll/certificates/<slug>/current.json`, or choose the
precise historical envelope named by the source SHA. The discovery branch can
move. Keep the immutable certificate file URL or a previously verified
envelope for reproducible use.

Use the trust root pinned in `scripts/trust/v3-root.json` of a reviewed,
signed EngiScrolls checkout. From that checkout, run:

```sh
npx tsx scripts/v3/cli.ts consume REPOSITORY_ID OWNER_ID CERTIFICATE_JSON pinned online CACHE_DIRECTORY
```

Supply the pinned certificate envelope, not a mutable branch link. The
`online` argument retrieves the signed checkpoint from the URL provisioned
with the root. A signed checkpoint file can be supplied explicitly, and `-`
uses the authenticated local checkpoint in offline mode. The consumer
records its highest accepted sequence, validates issuer scope and
revocations, confirms that the certificate is the latest issuance recorded
in the repository's certification Issue, and verifies the complete source
inventory before returning the skill path. Use the same cache directory to reuse a verified revision.
Report offline checkpoint freshness as unknown relative to the network.
Apply [Execution](EXECUTION.md) within the operator's scope.

## Prepare a new or updated release

Use [Authoring](AUTHORING.md) and validate the source-only package. Sign
the exact source commit with the authorized author's OpenPGP credentials.
Use a repository that the user authorizes for publication. When the pilot is authorized, use the repository's single open certification
Issue titled `EngiScrolls certification: <repositoryId>`. Open it once if it
does not exist, and request each later revision as a new comment there. A
maintainer's decision comment binds the repository and owner IDs, full SHA,
package root, signer and review level. The Agent Only
automated path requires a current portable delegation and a clean source
screening; it does not supply independent review.

After an authorized issuer returns the envelope, confirm its revision and
inventory, then place it in the source repository's certificate slot.
Update `current.json` and keep the same envelope as `<revision>.json`.
Use the verified platform `install` command with the worktree root and
fresh signed trust. Choose `history` for historical revisions or
`current` to update the discoverable slot. Review, sign and push the
certificate commit separately within the granted write scope. Afterwards the
certification account records the issuance in the Issue and stars the
repository. A placed certificate is not indexed until that record exists, and
an older certificate cannot replace a newer recorded one. The source
commit remains unchanged. Preserve all
prior immutable revisions and use the exact revision in feedback and
[project attribution](ATTRIBUTION.md).
