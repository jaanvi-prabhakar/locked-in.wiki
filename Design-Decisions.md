
## Reactive Backend (Spring WebFlux)

Chose WebFlux over Spring MVC for:
- Non-blocking I/O
- Scalability
- Future integration with reactive DB operations

**Tradeoff:** Steeper learning curve for beginners.



## Priority Handling

Used `none` as the default state instead of `low` to make prioritization an intentional action.



## Frontend State vs Backend Sync

Frontend uses local state for snappy UX, syncing only on `add`, `update`, or `delete`.

**Tradeoff:** Manual sync needed after changes.
