# EngiScrolls 3.1 certification and use

EngiScrolls 3.1 certifies a signed revision automatically. No maintainer
approves, waits or votes. Moderators only intervene by exception: they can
reject a request, revoke a certificate or suspend a repository. The registry
keeps no list of scrolls. GitHub hosts the source, the certificate and the
history; EngiScrolls verifies, signs and offers static search.

## Publish the first version

1. Validate the package. Sign the commit with the OpenPGP key registered on
   your GitHub account (`git commit -S`) and push it to the default branch.
   Only the repository owner or an administrator can request certification.
2. Add the `engiscroll` topic to the repository. Keep existing topics. Ask
   before changing repository settings. Search uses the topic to find the
   repository; certification does not need it.
3. Open Submit on the EngiScrolls site and enter the repository URL. Check the
   repository ID, owner ID and the exact commit SHA shown.
4. The first time only, install the EngiScrolls Certification GitHub App for
   this repository. It needs Metadata read, Contents write and Pull requests
   write to open one pull request; it cannot merge.
5. Post the command shown by Submit as a new comment in the certification
   intake Issue. The comment is public and is deleted after processing. An
   authorized local agent can post the same command with
   `gh issue comment` after the user approves the public post. Never paste a
   token into a website.
6. A valid request opens one pull request with `ENGISCROLL.cert.json` in your
   repository. Merge it under your repository's own rules. The scroll becomes
   discoverable after the merge and GitHub's search indexing.

Outcomes:

- `invalid`: the reply names the reason and the fix.
- `unauthorized`: the requester is not the owner or an administrator.
- `retry`: a temporary GitHub problem; post the same command again later.
- `denied`: a moderation restriction; the reply names how to appeal.

Find the result through the pull request link of your repository shown by
Submit.

## Publish an update

Sign and push the new revision, then request certification of the new SHA.
The previous version stays published until you merge the new pull request.
Nothing at Patternity changes, and your personal key is never needed by the
service.

## Use a certified EngiScroll

Use the Copy for Agent text. It pins the repository ID, package root, the
certified author revision, the inventory hash, the commit that holds the
certificate and its SHA-256. From a reviewed, signed checkout of
Patternity/engiscrolls, run the `cli.ts consume` command from that text. The
command does the following:

- authenticates fresh trust from `scripts/trust/v31-root.json`;
- checks revocations and suspensions;
- downloads the archive of the certified revision once;
- verifies every file against the signed inventory;
- reuses `ENGISCROLLS_HOME`.

The command refuses a revision older than one already accepted, unless the
pinned text explicitly names it. Offline use reports freshness as of the last
snapshot. An expired snapshot never installs a new package.

Automated Validation means the signed source, structure, schemas, limits and
policy passed. It does not establish correctness, safety or authorship. Read
`requirements.json` and `SKILL.md`, then agree the task and permissions with
the user. Certification grants no permission to execute, publish, star or
send feedback. With the user's consent, report problems to the source
repository through EngiScroll Feedback.

## Compatibility

Registry pull requests, maintainer grants and the 3.0 repository
certification pilot apply only to scrolls published before 3.1. See
[EngiScroll publishing](SCROLL_PUBLISHING.md), [Agent publication](AGENT_PUBLICATION.md)
and [Repository certification](REPOSITORY_CERTIFICATION.md).
