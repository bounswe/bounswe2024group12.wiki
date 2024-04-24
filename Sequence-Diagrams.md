Will finish this later -yusuf
# 1. View Profile
```mermaid
sequenceDiagram
    participant U as User
    participant S as System
    participant DB as Database

    U->>S: Request to view profile
    S->>DB: Retrieve profile data
    DB->>S: Return profile data
    S->>U: Display profile

    U->>S: Follow user
    S->>DB: Update followings
    DB->>S: Confirm follow
    S->>U: Display follow success

    U->>S: Block user
    S->>DB: Update block list
    DB->>S: Confirm block
    S->>U: Display block success

    U->>S: Report user
    S->>DB: Log report
    DB->>S: Confirm report
    S->>U: Display report success

    U->>S: Edit user profile
    S->>DB: Update user details
    DB->>S: Confirm edit
    S->>U: Display edit success
```

# 2. Logged in User Interactions
```mermaid
sequenceDiagram
    participant U as User
    participant S as System
    participant DB as Database

    U->>S: Logout
    S->>U: Confirm logout

    U->>S: Change password
    S->>DB: Update password
    DB->>S: Confirm password change
    S->>U: Display change success

    U->>S: Delete account
    S->>DB: Remove account data
    DB->>S: Confirm deletion
    S->>U: Display deletion success
```
# 3. Guest User Interactions
```mermaid
sequenceDiagram
    participant G as Guest
    participant S as System
    participant DB as Database
    participant E as Email System

    G->>S: Register (email, username, password)
    S->>DB: Save new user
    DB->>S: User saved
    S->>E: Send confirmation email
    E->>G: Confirmation email

    G->>E: Click confirmation link
    E->>S: Confirm registration
    S->>DB: Activate user account
    DB->>S: Account activated
    S->>G: Registration successful

    G->>S: Login (email, password)
    S->>DB: Validate user credentials
    DB->>S: Credentials valid
    S->>G: Login successful

    G->>S: Forget password
    S->>E: Send password reset email
    E->>G: Password reset email
    G->>E: Click reset link
    E->>S: Prompt reset password
    S->>DB: Update password
    DB->>S: Password updated
    S->>G: Password reset successful
```

