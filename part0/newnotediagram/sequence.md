```mermaid
sequenceDiagram
    participant user
    participant website

    user->>website: Open website(https://studies.cs.helsinki.fi/exampleapp/notes)  
    activate website
    website-->>user: page content with form and notes data
    deactivate website

    activate user
    user-->>user: Input new notes message
    user-->>user: Click button save
    deactivate user

    user->>website: POST : send new notes data
    activate website
    website-->>user: successfully create
    deactivate website 

    user->>website: GET : request notes data
    activate website
    website-->>user: return updated notes data
    deactivate website 

    
```