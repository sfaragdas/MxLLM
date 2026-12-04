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
| MX-001 | [Mendix Docs repository](https://github.com/mendix/docs/tree/73f599b8b4a2f498f3bb899de3082d729286a12d) | Shared concepts: data, logic, UI, security | [CC BY 4.0 at repo level](https://github.com/mendix/docs/blob/73f599b8b4a2f498f3bb899de3082d729286a12d/LICENSE); check individual files | Imported in part |
| MX-002 | [Naming conventions](https://docs.mendix.com/refguide/naming-convention-best-practices/) | Names, captions, folder organization | Mendix Docs; verify source revision and notices | Linked |
| MX-003 | [Modules](https://docs.mendix.com/refguide/modules/) | Responsibilities and module structure | Mendix Docs; verify source revision and notices | Linked |
| MX-004 | [Project management](https://docs.mendix.com/developerportal/project-management/) | Planning and collaboration | Mendix Docs; verify source revision and notices | Linked |
| MX-005 | [Version control](https://docs.mendix.com/refguide/version-control/) | Team workflow and versioning | Mendix Docs; verify source revision and notices | Linked |
| MX-006 | [Find Usages](https://docs.mendix.com/refguide/find-and-find-advanced/) | Impact analysis before edits or removal | Mendix Docs; verify source revision and notices | Linked |
| MX-007 | [Consistency errors](https://docs.mendix.com/refguide/consistency-errors/) | Model verification | Mendix Docs; verify source revision and notices | Linked |
| MX-008 | [Maia overview](https://docs.mendix.com/refguide/mendix-ai-assistance/) | Maia, custom AI provider, related capabilities | Mendix Docs; verify source revision and notices | Linked |
| MX-009 | [Studio Pro MCP Server](https://docs.mendix.com/refguide/studio-pro-mcp-server/) | MCP for working with an app model | Mendix Docs; verify source revision and notices | Linked |
| MX-010 | [MxCLI and its manual](https://github.com/mendixlabs/mxcli/tree/d4ae538a95adff7fe33e05e801534c1cd89e3239) | MDL, agent skills, example scripts and validation | [Apache 2.0 at repo level](https://github.com/mendixlabs/mxcli/blob/d4ae538a95adff7fe33e05e801534c1cd89e3239/LICENSE); check exceptions and notices | Imported in part |
| MX-011 | [Mendix Docs MCP](https://github.com/mendixlabs/mendix-doc-mcp) | Documentation retrieval, not model editing | Apache 2.0 for code; does not add a separate documentation corpus | Reference only |
| MX-012 | [Mx Codr](https://github.com/tgolembiewski/mx-codr/tree/0cd76f9b3ddd7d039cf995a13b3e39c8755965cf) | Workflow, project conventions and tests | Reuse rights not verified | Reference only |
| MX-013 | [MxCLI Playground](https://github.com/mendixlabs/mxcli-playground) | Demo project, tutorials and example scripts | Reuse rights not verified | Reference only |
| MX-014 | [Domain model](https://docs.mendix.com/refguide/domain-model/) | Entities, attributes and associations | Mendix Docs; verify source revision and notices | Linked |
| MX-015 | [Microflows](https://docs.mendix.com/refguide/microflows/) | Server-side application logic | Mendix Docs; verify source revision and notices | Linked |
| MX-016 | [Pages](https://docs.mendix.com/refguide/pages/) | UI structure, pages and forms | Mendix Docs; verify source revision and notices | Linked |
| MX-017 | [Access rules](https://docs.mendix.com/refguide/access-rules/) | Role-based access to records and attributes | Mendix Docs; verify source revision and notices | Linked |
| MX-018 | [MDL Quick Reference](https://github.com/mendixlabs/mxcli/blob/d4ae538a95adff7fe33e05e801534c1cd89e3239/docs/01-project/MDL_QUICK_REFERENCE.md) | Concrete MDL syntax and operations | Apache 2.0 at repo level; check revision, notices and exceptions | Linked |
| MX-019 | [MDL Feature Matrix](https://github.com/mendixlabs/mxcli/blob/d4ae538a95adff7fe33e05e801534c1cd89e3239/docs/01-project/MDL_FEATURE_MATRIX.md) | Identify supported, partial and unimplemented model features | Apache 2.0 at repo level; check revision, notices and exceptions | Linked |
| MX-020 | [Become a Rapid Developer](https://academy.mendix.com/link/paths/166/Become-a-Rapid-Developer) | Academy course outline and role-based learning progression | Public catalogue only; course content requires sign-in and reuse permission is not verified | Reference only |
| MX-021 | [Kiro Power for Studio Pro MCP](https://github.com/mendixlabs/kiropower-mendix-mcp/tree/62c2addf2adc2edf6d3edac10a1b4f7a2f1ec5e2) | MCP client workflow, conventions and development guidance | No license notice found in the pinned tree | Reference only |
| MX-022 | [Mendix Gradle plugin](https://github.com/mendixlabs/mendix-gradle-plugin/tree/6cf4f3f3c753fcdb70985adbdf159339998c59d0) | Checks, build and automation; secondary scope | Root Apache 2.0 and NOTICE; review individual files | Linked |
| MX-023 | [Mendix Academy public catalogue](https://academy.mendix.com/link/explore) | 7 Beginner and 4 Rapid paths; coverage only | Catalogue metadata only, no lessons or exam materials | Reference only |
| MX-024 | [Build Your App Using a Template](https://academy.mendix.com/link/paths/139/Build-Your-App-Using-a-Template) | Beginner application development | Public course overview only | Reference only |
| MX-025 | [Crash Course](https://academy.mendix.com/link/paths/82/Crash-Course) | Rapid track for developers with experience | Public course overview only | Reference only |
| MX-026 | [Build a Responsive Web App](https://docs.mendix.com/quickstarts/part1/) | First-app practice in the official Docs | Mendix Docs; verify source revision and notices | Linked |
| MX-027 | [Maia Learn](https://docs.mendix.com/refguide/maia-learn/) | Mendix learning concepts and Maia orientation | Mendix Docs; verify source revision and notices | Linked |

## Acquisition checkpoint · 2026-12-04

- Mendix Docs: **3,884 English Markdown** files acquired privately at the pinned revision in MX-001. A full file manifest includes paths, per-file hashes and licensing review flags. Of these, 1,078 are in the initial relevance bucket; that is not approval for training.
- MxCLI: **82 Markdown and 85 MDL** files staged privately and verified at the pinned revision in MX-010. The applicable root license and file checksums were preserved.
- Repo survey: 264 public repositories in Mendix and 118 in Mendix Labs catalogued. Ten complete pinned trees inspected in detail. A GitHub listing is not a license grant; Mx Codr, Kiro Power and MxCLI Playground remain references.
- Academy: **7 Beginner and 4 Rapid** public course records indexed. Lessons, exercises and exams were not copied; no reuse permission verified.

## Public repository snapshot

- [Mendix Docs](sources/mendix-docs/README.md): **103** source files from the pinned revision.
- [MxCLI](sources/mxcli/README.md): **58** source files from the pinned revision.
- [Academy knowledge by level](academy/README.md): original notes and public references only.
- [Mendix best-practices map](BEST_PRACTICES.md) and [source checksums](sources/SHA256SUMS.tsv).

The larger acquired corpus stays private. Legacy SDK material and a batch with credential-like examples were not published. No training records or evaluation split have been generated.
