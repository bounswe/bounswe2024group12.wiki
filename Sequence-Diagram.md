## View Profile
``` mermaid
```

## Logged in user interactions
``` mermaid
```

## Guest user interactions
``` mermaid
```

## View Main Page
``` mermaid
```

## Search
``` mermaid
sequenceDiagram
    participant User
    participant Server
    User ->> Server: search(category, term)
    Server ->> Server: Validate category and term
    alt category is GAME
        Server ->> Server: Search for games matching term
        Server -->> User: Return search results
    else category is REVIEW
        Server ->> Server: Search for reviews matching term
        Server -->> User: Return search results
    else category is LIST
        Server ->> Server: Search for lists matching term
        Server -->> User: Return search results
    else category is USER
        Server ->> Server: Search for users matching term
        Server -->> User: Return search results
    end
```

## Notification
``` mermaid
```

## Admin
``` mermaid
```

## Review
``` mermaid
```

## Game
``` mermaid
```

## List
``` mermaid
```