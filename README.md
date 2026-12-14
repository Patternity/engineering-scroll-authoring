# Engineering Scroll Authoring

Turn engineering work into a complete, reusable package that another agent can inspect and reproduce. Use this scroll for software methods, integrations, troubleshooting, configuration, audits and research when you have an authorized task or evidence to work from.

![From engineering evidence to a validated package](assets/cover.svg)

## Use with an agent

Share the [Engineering Scroll Authoring link](https://patternity.github.io/engiscrolls/scroll/249921293/engineering-scroll-authoring/) with your agent and describe your task. Include the engineering inputs it may use, where to put the result, and any limits on sharing.

The agent uses the link to find the approved package, check its integrity, and read the skill within your authorized scope. If it cannot do a step, it can ask for that specific help.

For offline use, you can download and verify the package manually or explicitly install it as an Agent Skill. See the [publishing guide](references/PUBLISHING_GUIDE.md) for registry contributions.

| Input | Output |
| --- | --- |
| A scoped engineering task, existing source or verified findings | A standalone package with instructions and requirements |
| Authorized evidence and a validation environment | Inventory, validation result and evidence summary |
| Redistribution constraints | License, limitations and proposed publication record |

## Prerequisites and environments

Use a compatible agent with scoped local file access, and Node.js and npm for the official validator. Git and OpenPGP signing are needed only when preparing signed publication. Check [requirements.json](requirements.json) before starting. The methodology is OS-independent in design. Runtime-specific behavior and individual hardware scenarios require separate verification.

## Evidence and limits

The expected output is a valid source-only package. The agent records what it actually inspected and tested. Publication and external operations require explicit authorization. A valid package may still contain engineering assumptions that need real-world reproduction.
