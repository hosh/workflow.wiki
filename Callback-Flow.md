# Callback Flow

The callbacks flow work like this:

1. `before_transition` (haltable)
2. `action` (haltable)
3. `on_transition`
4. `on_exit`
5. **Persistance** (via `update_column`, bypasses validations)
6. `on_entry`
7. `after_transition`