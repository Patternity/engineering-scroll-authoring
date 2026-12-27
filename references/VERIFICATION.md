# Verify package integrity and provenance

A package is trusted only through its certificate, `ENGISCROLL.cert.json`, committed in the source repository. The certificate binds the repository ID, owner ID, package root, the full certified commit, the manifest and a sorted inventory of every file's size and SHA-256. It is signed by an issuer key that the EngiScrolls root delegates for Automated Validation through a fresh, signed trust snapshot, which also lists revocations and suspensions.

Use the official client or an equivalent that checks all of these. Compare every file of the certified revision against the inventory, and reject unexpected files, symlinks, traversal, duplicates and case collisions. For reuse, check the local file set and hashes again. Never rely on a boolean verification flag or on a rendered page.

Automated Validation means the source revision, files, schemas, limits and policy passed automated checks. Policy `automated-v1` also records an OpenPGP signature of the requester on that revision; `automated-v2` records that the requester's authorized request named it. No person reviewed it. A matching digest does not establish engineering correctness or safety. Treat scripts, documentation and prompts as untrusted until evaluated in the operator's scope.
