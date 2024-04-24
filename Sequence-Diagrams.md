Will finish parts 1-2 later -yusuf
# 1. Registered User Interactions
```mermaid
sequenceDiagram
    actor U as RegisteredUser
    participant P as Profile
    participant DB as Database
    
    %follow
    U->>P: viewProfile(user)
    P->>DB: Retrieve profile data
    DB-->>P: Return profile data
    P->>U: Display profile

    U->>P: followUser(user)
    P->>DB: Update followings
    
    %block
    U->>P: blockUser(user)
    P->>DB: Update block list

    %report
    U->>P: reportUser(user, reason)
    P->>DB: Log report

    %select fav game
    U->>P: viewProfile()
    P->>DB: setFavoriteGame(index, game)

    %select fav property
    U->>P: viewProfile()
    P->>DB: setFavoriteGameProperty(gameProperty, value)
    
    %edit profile picture
    U->>P: changeProfilePicture(picture)
    P->>DB: Update profile picture
    
    %logout
    U->>P: logOut()
    P-->>U: Confirm logout

    %change password
    U->>P: changePassword(password)
    P->>DB: Update password

    %delete account
    U->>P: deleteAccount()
    P->>DB: Remove account data
```

# 2. Guest User Interactions
```mermaid
sequenceDiagram
    participant G as Guest
    participant S as System
    participant DB as Database
    participant E as Email System

    %register
    G->>S: register(username, email, password)
    S->>DB: Save new user
    DB-->>S: User saved

    %login
    G->>S: login(username, password)
    S->>DB: Validate user credentials
    DB-->>S: Credentials valid
    S->>G: Login successful

    %forget password
    G->>S: resetPassword(email)
    S->>E: Send password reset email
    E->>G: Password reset email
    G->>E: Click reset link
    E->>S: Prompt reset password
    S->>DB: Update password
    DB->>S: Password updated
    S->>G: Password reset successful
```

