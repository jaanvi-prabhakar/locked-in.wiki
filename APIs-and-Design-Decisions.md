
### Component Breakdown
- **Frontend**: React with modular components and basic routing
- **Backend**: Spring Boot (WebFlux for async/non-blocking support)
- **Database**: MongoDB (via Spring Data Reactive Mongo)

## API Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | `/api/goals` | Get all goals |
| GET    | `/api/goals/completed` | Get only completed goals |
| POST   | `/api/goals` | Create a new goal |
| PUT    | `/api/goals/{id}` | Update goal (description, due date, priority) |
| PUT    | `/api/goals/{id}/complete` | Mark goal as complete |
| PUT    | `/api/goals/{id}/incomplete` | Revert completion |
| DELETE | `/api/goals/{id}` | Delete a goal |

### Sample Goal JSON
```json
{
  "title": "Finish project",
  "description": "Work on frontend polish",
  "dueDate": "2025-07-10",
  "priority": "high"
}
```


## Design Decisions and TradeOffs
Area | Decision | Tradeoff
-- | -- | --
Backend | Used Spring WebFlux | Async benefits, but harder debugging
DB | MongoDB over SQL | Flexible schema, less rigid constraints
Priority | Default: none | Easier for users, but adds UI fallback logic
Sorting | Client-side | Faster dev, but heavier client work
Gamification | Planned for next version | Prioritizing stability for v1

</body></html>