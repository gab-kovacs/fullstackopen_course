Create a diagram depicting the situation where the user goes to the single-page app version of the notes app at https://studies.cs.helsinki.fi/exampleapp/spa.

```mermaid
sequenceDiagram
    participant browser
    participant server
    browser->>server: GET studies.cs.helsinki.fi/exampleapp/spa
    activate server
    server-->>browser: HTML document
    deactivate server
    browser->>server: GET studies.cs.helsinki.fi/exampleapp/main.css
    activate server
    server-->>browser: CSS file
    deactivate server
    browser->>server: GET studies.cs.helsinki.fi/exampleapp/spa.js
    activate server
    server-->>browser: JavaScript source file (spa.js)
    deactivate server
    note right of browser: Browser starts executing the source file and fetches the JSON data file
    browser->>server: GET studies.cs.helsinki.fi/exampleapp/data.json
    activate server
    server-->>browser: JSON data file
    deactivate server
    note right of browser: Browser processes the data file and updates the rendered page
```
