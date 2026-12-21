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

Authenticate the trust snapshot independently of the certificate and
retain the highest observed trust sequence. From the trusted platform
checkout, run `npx tsx scripts/v3/cli.ts consume REPOSITORY_ID CERTIFICATE TRUST_SNAPSHOT CACHE_DIRECTORY TRUST_SEQUENCE_FLOOR`.
This validates issuer authority, revocations and repository identity,
reconstructs the approved source tree if necessary, and compares its
inventory before exposing the verified skill. Apply the scope in
[Execution](EXECUTION.md) and follow only the relevant skill references.

If using a local trust snapshot offline, report the time of that snapshot.
A cached certificate does not tell you whether it has since been revoked
or superseded. Preserve previous verified source revisions and existing
authorization and preferences.

## Prepare a new or updated release

Use [Authoring](AUTHORING.md) and validate the source-only package. Sign
the exact source commit with the authorized author's OpenPGP credentials.
Use a repository that the user authorizes for publication. The pilot
proposal is to use GitHub Issues for certification requests with the
repository URL, full SHA and package root. The serial protected review
remains mandatory until the Issue decision workflow is approved.

After an authorized issuer returns the envelope, confirm its revision and
inventory, then place it in the source repository's certificate slot.
Update `current.json` and keep the same envelope as `<revision>.json`.
Commit the certificate after the approved source commit. Preserve all
prior immutable revisions and use the exact revision in feedback and
[project attribution](ATTRIBUTION.md).
