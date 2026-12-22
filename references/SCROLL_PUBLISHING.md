# Publish an EngiScroll revision

> Compatibility: this module describes publication before EngiScrolls 3.1. New publications follow [Certification](CERTIFICATION.md); they need no registry pull request and no maintainer approval or grant.

Validate the approved source-only package against the exact manifest convention and review redistribution rights. For a new release update its own version as appropriate, preserve the stable ID, and sign every relevant author and registry commit with your existing OpenPGP key. Keep past revisions available and document substantiated changes. For current signed workflows and organization delegation, follow the [existing publishing guide](PUBLISHING_GUIDE.md).

Submit the exact Git revision and package root through the registry procedure only when authorized. Never self-approve on behalf of an external contributor. A failed validation should lead to a corrected revision followed by exact-head moderation.

For agent-authored or collaboratively authored work, classify the package and
check eligibility in [Agent publication](AGENT_PUBLICATION.md). Keep the existing
user authorization and delegated GitHub scope for every external mutation.
