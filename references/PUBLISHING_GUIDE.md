# Prepare publication

Obtain explicit permission to share the exact material. Use a public repository owned by the authenticated user or administered by them. Confirm organizational authority before using an organization's repository. Run the official package validator (`npm run package:validate -- PATH`) and review its inventory. Include the license and review redistribution rights with the [source review guide](SECURITY_GUIDE.md).

Commit the package and sign the commit with the OpenPGP key registered on the user's GitHub account. Confirm that GitHub shows it as verified by the user's own key: a commit created by GitHub, such as a pull request merge, cannot be certified. Then follow [Certification](CERTIFICATION.md). For an update, keep the stable package ID and repository, bump the release, and record substantiated changes. Earlier certified revisions stay addressable in the repository's history.
