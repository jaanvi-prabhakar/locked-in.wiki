## Frontend

### Component Structure
- **Modular Design**: Split into `GoalTracker`, `GoalCard`, and future `Dashboard` components to promote separation of concerns and reusability.

### State Management
- **React State Hooks** (`useState`, `useEffect`) used for responsiveness and local UI updates.
- **Sync with Backend** only occurs on creation, update, delete, or completion of goals.
  - **Tradeoff**: Requires manual refetch or sync after backend operations.

### Priority Labels
- Chose `"none"` as the default to encourage users to **intentionally** assign a priority.
- Priority options: `"low"`, `"medium"`, `"high"`, `"none"`.

### User Experience
- Goals can only be edited if they are not marked as complete.
- **Title is not editable** once saved to reduce accidental renaming (can be revisited later).
- Used emojis for icons as placeholders in MVP.
  - **Planned**: Upgrade to professional icon libraries (e.g., Material UI or FontAwesome).

## Backend

### Tech Stack
- **Spring WebFlux**: Chosen for reactive, non-blocking I/O and future scalability.
- **MongoDB**: Selected for schema flexibility and fast iteration during MVP stage.

### WebFlux vs Spring MVC
- Pros:
  - Asynchronous, scalable, and efficient with system resources.
  - Works well with reactive MongoDB repositories.
- Tradeoff:
  - Steeper learning curve, especially for developers new to reactive programming.

## Design Philosophy

### Minimal Viable Product (MVP) Scope
- Focused on core functionality (add, view, edit, delete, complete goals).
- Omitted login/user authentication initially to reduce development time.

### Priority Handling
- Default is `"none"` instead of `"low"` to require **explicit user action** for prioritizing.
- Avoids assumptions about task importance.

## Summary of Tradeoffs

| Feature                       | Decision Made                     | Tradeoff                                                  |
|------------------------------|-----------------------------------|-----------------------------------------------------------|
| Reactive Backend             | Spring WebFlux                    | Steeper learning curve                                    |
| Default Priority             | `"none"`                          | Requires intentional user input                           |
| Frontend State Handling      | Local state + fetch               | Manual sync needed after backend operations               |
| Edit Rules                   | Only non-completed, title locked  | Less flexibility, but reduces accidental changes          |
| Icons                        | Emojis in MVP                     | Looks less professional – will be improved                |
| Login/Auth                   | Not included in MVP               | Limits user personalization and multi-user features       |
