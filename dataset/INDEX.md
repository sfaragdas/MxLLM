# MxLLM dataset index

This is the canonical catalogue for everything considered for the dataset, not a list of files already ingested. See [scope](SCOPE.md) and [training and export plan](../how-to/README.md).

- **Linked**: located and catalogued; no source content or training record is stored here.
- **Imported**: reviewed source material is present, with its exact upstream revision, local path and reuse information.
- **Training-ready**: an authored example has been verified, assigned to a split and approved for export.
- **Reference only**: useful to consult, but not approved for copying or training.
- **Evaluation only**: held out by task family or project; never included in training exports.

Give each item a stable ID. Register new finds broadly within scope, but do not publish their contents automatically. Before importing, record the exact revision/version, path, original author and attribution, file-level license or permission, and any exceptions. When a record is added, link its local path and the source IDs that support it. Use tags for shared Mendix expertise, Maia, MxCLI and MCP. Until those checks are done, a branch URL is a pointer, not a version pin.

## Sources

| ID | Source | Coverage | Reuse note | Status |
| --- | --- | --- | --- | --- |
| MX-001 | [Mendix Docs repository](https://github.com/mendix/docs) | Shared concepts: data, logic, UI, security | [CC BY 4.0 at repo level](https://github.com/mendix/docs/blob/development/LICENSE); check individual files | Linked |
| MX-002 | [Naming conventions](https://docs.mendix.com/refguide/naming-convention-best-practices/) | Names, captions, folder organization | Mendix Docs; verify source revision and notices | Linked |
| MX-003 | [Modules](https://docs.mendix.com/refguide/modules/) | Responsibilities and module structure | Mendix Docs; verify source revision and notices | Linked |
| MX-004 | [Project management](https://docs.mendix.com/developerportal/project-management/) | Planning and collaboration | Mendix Docs; verify source revision and notices | Linked |
| MX-005 | [Version control](https://docs.mendix.com/refguide/version-control/) | Team workflow and versioning | Mendix Docs; verify source revision and notices | Linked |
| MX-006 | [Find Usages](https://docs.mendix.com/refguide/find-and-find-advanced/) | Impact analysis before edits or removal | Mendix Docs; verify source revision and notices | Linked |
| MX-007 | [Consistency errors](https://docs.mendix.com/refguide/consistency-errors/) | Model verification | Mendix Docs; verify source revision and notices | Linked |
| MX-008 | [Maia overview](https://docs.mendix.com/refguide/mendix-ai-assistance/) | Maia, custom AI provider, related capabilities | Mendix Docs; verify source revision and notices | Linked |
| MX-009 | [Studio Pro MCP Server](https://docs.mendix.com/refguide/studio-pro-mcp-server/) | MCP for working with an app model | Mendix Docs; verify source revision and notices | Linked |
| MX-010 | [MxCLI and its manual](https://github.com/mendixlabs/mxcli) | MDL, agent skills, example scripts and validation | [Apache 2.0 at repo level](https://github.com/mendixlabs/mxcli/blob/main/LICENSE); check exceptions and notices | Linked |
| MX-011 | [Mendix Docs MCP](https://github.com/mendixlabs/mendix-doc-mcp) | Documentation retrieval, not model editing | Apache 2.0 for code; does not add a separate documentation corpus | Reference only |
| MX-012 | [Mx Codr](https://github.com/tgolembiewski/mx-codr) | Workflow, project conventions and tests | Reuse rights not verified | Reference only |
| MX-013 | [MxCLI Playground](https://github.com/mendixlabs/mxcli-playground) | Demo project, tutorials and example scripts | Reuse rights not verified | Reference only |
| MX-014 | [Domain model](https://docs.mendix.com/refguide/domain-model/) | Entities, attributes and associations | Mendix Docs; verify source revision and notices | Linked |
| MX-015 | [Microflows](https://docs.mendix.com/refguide/microflows/) | Server-side application logic | Mendix Docs; verify source revision and notices | Linked |
| MX-016 | [Pages](https://docs.mendix.com/refguide/pages/) | UI structure, pages and forms | Mendix Docs; verify source revision and notices | Linked |
| MX-017 | [Access rules](https://docs.mendix.com/refguide/access-rules/) | Role-based access to records and attributes | Mendix Docs; verify source revision and notices | Linked |
| MX-018 | [MDL Quick Reference](https://github.com/mendixlabs/mxcli/blob/main/docs/01-project/MDL_QUICK_REFERENCE.md) | Concrete MDL syntax and operations | Apache 2.0 at repo level; check revision, notices and exceptions | Linked |
| MX-019 | [MDL Feature Matrix](https://github.com/mendixlabs/mxcli/blob/main/docs/01-project/MDL_FEATURE_MATRIX.md) | Identify supported, partial and unimplemented model features | Apache 2.0 at repo level; check revision, notices and exceptions | Linked |

## Local corpus

No imported source files or training-ready records yet. Add each local file here with its source ID, observed version, review state and training or evaluation split.
