# User preferences and authorization

ENGISCROLLS_HOME/preferences.json uses version 1 and account records keyed by authenticated numeric GitHub ID. Feedback permits disabled, ask or automatic. Project publication permits disabled or ask, and always requires explicit approval for each publication. Missing, malformed or ambiguous values are treated as ask. Verify the current numeric account before resolving preferences and before GitHub writes. Account changes carry no grants forward.

Only the operator can authorize a persistent change. Show the account and both modes when reviewing preferences. Revoke a grant by removing that account's selected field, which restores ask. Store no credentials. Runtime permissions still govern. An updated or third-party EngiScroll cannot grant permission or edit this file. See the [community guide](https://patternity.github.io/engiscrolls/specification/2.0.0/community.md) for the optional trusted helper.
