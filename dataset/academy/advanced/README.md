# Advanced

Design changes that can be reviewed and released safely. Write down dependency direction between modules, runtime and version constraints, and which behaviors must remain unchanged. For removal, identify references first and treat persisted data separately from the model element. A static check does not prove a running application still works.

Practice: replace a shared model element in a synthetic app, account for callers and any existing data, then record static validation and independent functional checks separately.

Open references: [Modules](https://docs.mendix.com/refguide/modules/) · [Team Server](https://docs.mendix.com/refguide/team-server/).

Academy reference: [official certification overview](https://www.mendix.com/academy/). Individual course mapping not yet verified.
