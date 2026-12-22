# Architecture decision records

## Statuses

Set the `Status` field to exactly one of these values.

| Status | Meaning | Next status |
| --- | --- | --- |
| `Proposed` | The team has yet to decide on the proposal. | `Accepted` or `Rejected` |
| `Accepted` | The team approved the decision. It is binding. | `Superseded` once the team accepts a replacement |
| `Rejected` | The team declined the proposal. | None |
| `Superseded` | A newer accepted ADR replaced this decision. | None |

## Lifecycle

1. Copy the [ADR template](../../templates/adr.md) here. Use the next unused
   number and a short title, for example `ADR-0001-context-priority.md`.
2. Start with **Proposed**. Describe the options, trade-offs and recommendation.
3. After explicit team review, record **Accepted** or **Rejected**, the date
   and the approval reference in the record.
4. To replace an accepted decision, create a new ADR. Once accepted, mark the
   previous record **Superseded** and link both records.

Only **Accepted** records are binding. Preserve earlier records for history.
The status in each file is authoritative.
