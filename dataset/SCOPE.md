# Dataset scope · v0.2

**Goal:** teach one model to work as a Mendix expert: plan and maintain a project, design and build features, understand existing applications, safely add, modify or remove elements, and verify the outcome through Maia, MxCLI or Studio Pro MCP. Not a corpus about a specific industry or an archive of all Mendix documentation.

## Include first

1. **Data and domain models:** modules, entities, attributes, associations, constraints, validation and the impact of schema changes.
2. **Application logic:** microflows and nanoflows, expressions, state changes, errors, persistence and transactions.
3. **UI:** pages, forms, lists, navigation and standard widgets; connect them to data and logic.
4. **Access and quality:** application/module roles, entity and page access, consistency checks, builds and functional acceptance. Teach verification, not just generation.
5. **Tool-specific representations:** Maia context and observable results; MxCLI/MDL read, change and validation; Studio Pro MCP tool schemas, calls and results. Label the Studio Pro and tool versions. Keep tool details separate from shared Mendix concepts.

Prioritize three types of examples: **inspect and explain**, **implement a scoped change**, and **diagnose and correct a development error**. Cover creating small features and modifying existing applications. Include a verified answer or change plus evidence; do not treat unverified model output as ground truth.

## Expert practices are core

- **Run a project:** turn requirements into stories and acceptance criteria; plan increments, choose model boundaries, work on branches, review changes, document decisions and hand off a verified release.
- **Organize the application:** use meaningful module and folder boundaries, naming and captions, clear module interfaces, and deliberate reuse. Include alternative designs and when each is appropriate. Distinguish documented platform constraints from conventions or team preferences.
- **Evolve without breaking the app:** teach adding, renaming, moving and removing elements, tracing usages and dependencies, accounting for data and access impact, fixing consistency errors, and validating the resulting app. A successful tool call alone is not proof.
- **Keep three ways of working:** for shared tasks, record equivalent representations for Maia, MxCLI and MCP where supported. Include limitations and human interventions instead of inventing missing traces.

## Defer

Cloud deployment, licensing and billing guides, infrastructure, external integrations, native/mobile, custom Java/JavaScript, exhaustive widget catalogues and old platform versions. Add these only once they serve a defined task family. No customer projects, personal data, credentials, or material without verified reuse rights in this public repository.

## First intake

Start with the relevant sections of [Mendix Docs](https://github.com/mendix/docs) and the [MxCLI manual and examples](https://github.com/mendixlabs/mxcli). Verify licenses and file-specific exceptions before reuse. Use [Mx Codr](https://github.com/tgolembiewski/mx-codr) as a workflow reference until reuse rights are clear. Keep a versioned source manifest and distinguish source material from authored training records. Hold out entire task families or projects before generating equivalents for the three paths. Start with one shared set of capabilities; mark a path unavailable if its support is not demonstrated.

## Expert-practice source intake

These are source references, not copied training examples. Record ownership, license, retrieval date and upstream revision at intake.

| Official Mendix reference | What to collect |
| --- | --- |
| [Naming conventions](https://docs.mendix.com/refguide/naming-convention-best-practices/) | Names and captions, folder organization, reasons behind conventions |
| [Modules](https://docs.mendix.com/refguide/modules/) | Module structure, responsibility boundaries and dependencies |
| [Project management](https://docs.mendix.com/developerportal/project-management/) | Project collaboration, planning and delivery workflow |
| [Version control](https://docs.mendix.com/refguide/version-control/) | Team workflow for branches, commits and integration |
| [Find Usages](https://docs.mendix.com/refguide/find-and-find-advanced/) | Impact analysis before changing or removing an element |
| [Consistency errors](https://docs.mendix.com/refguide/consistency-errors/) | Distinguish problems detected by the modeler from behavior that needs runtime tests |
