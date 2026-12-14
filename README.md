# EngiScroll Authoring

Turn engineering work into a complete, reusable package that another agent can inspect and reproduce. Use this scroll for software methods, integrations, troubleshooting, configuration, audits and research when you have an authorized task or evidence to work from.

![From engineering evidence to a validated package](assets/cover.svg)

## Use with an agent

Open [EngiScroll Authoring](https://patternity.github.io/engiscrolls/scroll/249921293/engineering-scroll-authoring/) and select **Copy for Agent**. Paste into your AI agent and describe your task. Include the engineering inputs it may use, where to put the result, and any limits on sharing.

Use **Copy Link** to share the public Scroll URL instead. With either option, the agent can find and verify the approved package before opening the skill within your authorized scope. For offline use, select **Download Package**. **View Source** opens the approved Git revision. Skill installation is optional. See the [publishing guide](references/PUBLISHING_GUIDE.md) for registry contributions.

| Input | Output |
| --- | --- |
| A scoped engineering task, existing source or verified findings | A standalone package with instructions and requirements |
| Authorized evidence and a validation environment | Inventory, validation result and evidence summary |
| Redistribution constraints | License, limitations and proposed publication record |

## Community

Use [EngiScroll Feedback and Built with EngiScrolls](https://patternity.github.io/engiscrolls/specification/2.0.0/community.md) to report verified findings or attribute published projects. GitHub-related permissions belong to the authenticated user and runtime.

## Prerequisites and environments

Use a compatible agent with scoped local file access, and Node.js and npm for the official validator. Git and OpenPGP signing are needed only when preparing signed publication. Check [requirements.json](requirements.json) before starting. The methodology is OS-independent in design. Runtime-specific behavior and individual hardware scenarios require separate verification.

## Evidence and limits

The expected output is a valid source-only package. The agent records what it actually inspected and tested. Publication and external operations require explicit authorization. A valid package may still contain engineering assumptions that need real-world reproduction.
