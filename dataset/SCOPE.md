# Dataset scope · v0.1

**Goal:** teach one Mendix development model to understand an existing application, choose a correct change, express it through the available tools, and verify the outcome. Not a corpus about a specific industry or an archive of all Mendix documentation.

## Include first

1. **Data and domain models:** modules, entities, attributes, associations, constraints, validation and the impact of schema changes.
2. **Application logic:** microflows and nanoflows, expressions, state changes, errors, persistence and transactions.
3. **UI:** pages, forms, lists, navigation and standard widgets; connect them to data and logic.
4. **Access and quality:** application/module roles, entity and page access, consistency checks, builds and functional acceptance. Teach verification, not just generation.
5. **Tool-specific representations:** Maia context and observable results; MxCLI/MDL read, change and validation; Studio Pro MCP tool schemas, calls and results. Label the Studio Pro and tool versions. Keep tool details separate from shared Mendix concepts.

Prioritize three types of examples: **inspect and explain**, **implement a scoped change**, and **diagnose and correct a development error**. Cover creating small features and modifying existing applications. Include a verified answer or change plus evidence; do not treat unverified model output as ground truth.

## Defer

Cloud deployment, licensing and billing guides, infrastructure, external integrations, native/mobile, custom Java/JavaScript, exhaustive widget catalogues and old platform versions. Add these only once they serve a defined task family. No customer projects, personal data, credentials, or material without verified reuse rights in this public repository.

## First intake

Start with the relevant sections of [Mendix Docs](https://github.com/mendix/docs) and the [MxCLI manual and examples](https://github.com/mendixlabs/mxcli). Verify licenses and file-specific exceptions before reuse. Use [Mx Codr](https://github.com/tgolembiewski/mx-codr) as a workflow reference until reuse rights are clear. Keep a versioned source manifest and distinguish source material from authored training records. Hold out entire task families or projects before generating equivalents for the three paths. Start with one shared set of capabilities; mark a path unavailable if its support is not demonstrated.
