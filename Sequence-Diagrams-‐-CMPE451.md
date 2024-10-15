To be continued<br>
All users below can do everything that is above them.

# 1. Guest User Interactions

<details>
<summary> 1.1 Register </summary>

```mermaid
sequenceDiagram
    actor G as Guest User
    participant S as System
    participant DB as Database

    %register
    G->>S: register(username, email, password)
    S->>DB: Save new user
    alt Successful
      DB-->>S: User saved
      S-->>G: Successful
    else Failure
      DB-->>S: Failure
      S-->>G: Failure
    end
    
```
</details>

## 1.2 View Comment
## 1.3 View Post
## 1.4 Search Post
## 1.5 Filter Post
## 1.6 View Profile

# 2. Registered User Interactions
## 2.1 Login
## 2.2 Delete Own Profile
## 2.3 Report User
## 2.4 Delete Own Post
## 2.5 Like Post
## 2.6 Comment Post

# 3. Rookie User Interactions

<details>
<summary> 3.1 Follow User </summary>

```mermaid
sequenceDiagram
    actor U as User
    participant P as Profile
    participant DB as Database

    %follow
    U->>P: followUser(user)
    P->>DB: Update followings
    alt Successful
      DB-->>P: Success
      P->>U: Success
    else Failure
      DB-->>P: Failure
      P-->>U: Failure
    end
```
</details>

<details>
<summary> 3.2 Unfollow User </summary>

```mermaid
sequenceDiagram
    actor U as User
    participant P as Profile
    participant DB as Database

    %follow
    U->>P: unfollowUser(user)
    P->>DB: Update followings
    alt Successful
      DB-->>P: Success
      P->>U: Success
    else Failure
      DB-->>P: Failure
      P-->>U: Failure
    end
```
</details>

## 3.2 Upvote post
## 3.3 Go to Archive 

# 4. Specialist User Interactions
# 5. Expert User Interactions
# 6. Legend User Interactions
# 7. Admin User Interactions