# Intermediate

Separate the business operation from the page that triggers it. Name logic by its intent, place it with the module that owns the business rule, and identify its callers before replacing it. Model relationships deliberately; a convenient UI path is not a reason to grant broader data access. Try the normal case, incomplete data, and an unauthorized caller before review.

Practice: consolidate duplicate approval logic into one operation without broadening access or changing the result for existing callers.

Open references: [Modules](https://docs.mendix.com/refguide/modules/) · [Microflows](https://docs.mendix.com/refguide/microflows/) · [Access Rules](https://docs.mendix.com/refguide/access-rules/).

Academy reference: [official certification overview](https://www.mendix.com/academy/). Individual course mapping not yet verified.
