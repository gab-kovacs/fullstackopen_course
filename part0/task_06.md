Create a diagram depicting the situation where the user creates a new note using the single-page version of the app.

```mermaid
sequenceDiagram
    participant browser
    participant server
    browser->>server: POST studies.cs.helsinki.fi/exampleapp/new_note_spa
    activate server
    server-->>browser: Status: 201 created
    deactivate server
    note right of browser: Browser updates the document displayed
```
