# Choose the package contract

Start with the exact [2.0.0 specification](https://patternity.github.io/engiscrolls/specification/2.0.0/README.md) and [manifest schema](https://patternity.github.io/engiscrolls/schemas/manifest/2.0.0/schema.json). Read the [Agent Skills specification](https://agentskills.io/specification) for name, description and progressive disclosure. Select only supported README capabilities. Use the exact matching manifest URL and keep version values separate.

Use a reviewed EngiScrolls checkout containing the package validator. Verify the checkout commit against the published release or protected revision before installing dependencies. From that trusted checkout run npm ci --ignore-scripts and then npm run package:validate -- /absolute/path/to/package. The validator reads the package as data. It does not execute package contents. Do not invent a competing schema or weaken a failed check.
