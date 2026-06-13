# Work-Item Status Labels

The matt skills speak in terms of five canonical work-item states. This file maps those states to the actual label strings used in this repo's issue tracker.

| Canonical state   | Label in our tracker | Meaning                                                        |
| ----------------- | -------------------- | -------------------------------------------------------------- |
| `needs-triage`    | `needs-triage`       | Maintainer needs to evaluate this issue                        |
| `needs-info`      | `needs-info`         | Waiting on reporter for more information                       |
| `ready-for-agent` | `ready-for-agent`    | Fully specified, ready for an agent without more human context |
| `ready-for-human` | `ready-for-human`    | Requires human implementation                                  |
| `wontfix`         | `wontfix`            | Will not be actioned                                           |

These are status labels, not a requirement to install a separate triage skill. When a matt skill or the user mentions a state, use the corresponding label string from this table.

If this repo does not track issue status, keep the defaults. Edit the right-hand column to match whatever vocabulary you actually use.
