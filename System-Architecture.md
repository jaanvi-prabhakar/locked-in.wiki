## Architecture Overview
- Frontend: React
- Backend: Spring WebFlux + MongoDB
- Deployment: Localhost (development) [to be hosted for production]

## Diagrams
- Component diagram
- API request/response flow
- MongoDB schema

## Data Model
```
{
  id: "string",
  title: "string",
  description: "string",
  dueDate: "yyyy-mm-dd",
  createdAt: "yyyy-mm-dd",
  completionDate: "yyyy-mm-dd",
  priority: "none | low | medium | high",
  completed: "boolean"
}
