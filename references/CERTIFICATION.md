# EngiScrolls certification and use

EngiScrolls certifies an exact revision automatically. No maintainer
approves, waits or votes. Moderators only intervene by exception: they can
reject a request, revoke a certificate or suspend a repository. EngiScrolls
keeps no list of scrolls. GitHub hosts the source, the certificate and the
history; EngiScrolls verifies, signs and offers static search.

## Publish the first version

1. Validate the package and commit it to the default branch. Signing the
   commit with the OpenPGP key registered on your GitHub account
   (`git commit -S`) is optional; when present, the certificate records it.
   Only the repository owner or an administrator can request certification,
   and the request names the exact commit.
2. Add the `engiscroll` topic to the repository. Keep existing topics. Ask
   before changing repository settings. Search uses the topic to find the
   repository; certification does not need it.
3. Open Submit on the EngiScrolls site and enter the repository URL. Check the
   repository ID, owner ID and the exact commit SHA shown.
4. The first time only, install the EngiScrolls Certification GitHub App for
   this repository. It needs Metadata read, Contents write and Pull requests
   write to open one pull request; it cannot merge.
5. Post the command shown by Submit as a new comment in the certification
   intake Issue, from the account of the owner or an administrator. The
   comment authorizes that exact commit; it is public and is deleted after
   processing. After the user approves the public post, an authorized local
   agent can post it with `gh issue comment`, and a cloud agent with its
   GitHub connector ([Cloud agents](CLOUD_CONNECTORS.md)). Never paste a token
   into a website.
6. A valid request opens one pull request with `ENGISCROLL.cert.json` in your
   repository. Merge it under your repository's own rules. The scroll becomes
   discoverable after the merge and GitHub's search indexing.

Outcomes:

- `invalid`: the reply names the reason and the fix.
- `unauthorized`: the requester is not the owner or an administrator.
- `retry`: a temporary GitHub problem; post the same command again later.
- `denied`: a moderation restriction; the reply names how to appeal.
- `certified`: the commit already holds the certificate for these files, for
  example the merge of a certificate pull request. Change the package and
  bump the version before requesting again.

Find the result through the pull request link of your repository shown by
Submit.

## Publish an update

Commit the new revision to the default branch, then request certification of
the new SHA.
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

Automated Validation means the source revision, structure, schemas, limits
and policy passed. The certificate's policy shows what authorized the source:
`automated-v1` for a commit signed by the requester, `automated-v2` for an
exact commit named in the requester's authorized request. It does not establish correctness, safety or authorship. Read
`requirements.json` and `SKILL.md`, then agree the task and permissions with
the user. Certification grants no permission to execute, publish, star or
send feedback. With the user's consent, report problems to the source
repository through EngiScroll Feedback.
