Create a similar diagram depicting the situation where the user creates a new note on the page https://studies.cs.helsinki.fi/exampleapp/notes by writing something into the text field and clicking the Save button.

```mermaid
sequenceDiagram
    participant browser
    participant server
    note right of browser: Save button is clicked
    browser->>server: POST studies.cs.helsinki.fi/exampleapp/new_note (payload: text field content)
    activate server
    server-->>browser: 302: redirect to /exampleapp/notes
    deactivate server
    browser->>server: GET studies.cs.helsinki.fi/exampleapp/notes
    activate server
    server-->>browser: HTML page
    deactivate server
    browser->>server: GET studies.cs.helsinki.fi/exampleapp/main.css
    activate server
    server-->>browser: CSS file
    deactivate server
    browser->>server: GET studies.cs.helsinki.fi/exampleapp/main.js
    activate server
    server-->>browser: JavaScript source file
    deactivate server
    note right of browser: Browser starts executing the source file and fetches the JSON data file
    browser->>server: GET studies.cs.helsinki.fi/exampleapp/data.json
    activate server
    server-->>browser: JSON data file
    deactivate server
    note right of browser: Browser processes the data file and updates the rendered page
    
```
