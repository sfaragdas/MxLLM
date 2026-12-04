# Mendix best practices: source map

Official recommendations are spread across the reference guide. Start with the dedicated best-practices section, then consult the feature-specific guide before writing or evaluating examples.

| Topic | Official source | What to capture in an original example |
| --- | --- | --- |
| Overall modeling | [Modeling Best Practices](https://docs.mendix.com/refguide/modeling-best-practices/) · [General Development Best Practices](https://docs.mendix.com/refguide/general-best-practices/) | Show a concrete design choice, its reason, and how to verify it. |
| Naming and conventions | [Naming Convention Best Practices](https://docs.mendix.com/refguide/naming-convention-best-practices/) | Distinguish an internal identifier from a user-facing caption. Show why the name fits its scope, rather than memorizing a prefix alone. |
| Modules and boundaries | [Modules](https://docs.mendix.com/refguide/modules/) | Explain who owns the model element and why dependencies point in that direction. Distinguish Mendix's supported module structure from team-specific folder rules. |
| Data access | [Access Rules](https://docs.mendix.com/refguide/access-rules/) | Verify what an authorized and an unauthorized role can actually read or write, not just what the page displays. |
| Logic | [Microflows](https://docs.mendix.com/refguide/microflows/) | Exercise normal, rejected and error cases separately; show where business rules are enforced. |
| Team work | [Team Server](https://docs.mendix.com/refguide/team-server/) | Identify the change, review boundary, release and rollback evidence. |

The examples column is MxLLM guidance, not an official Mendix syllabus or a copy of Academy lessons. Record the version and whether a rule is recommended by Mendix, chosen by the team, or imposed by the runtime. Keep verification and actual tool limitations separate for Maia, MxCLI and MCP.
