(part 1-2 düzenlemeye devam edicem - yusuf)
databseden hangi komutlarla çekiyoruz / follow vs diğer userın page'inden mi olucak, öyle ise o page'e nasıl ulaşıcaz /unf, friend requests vs neden use casede yok nasıl olucak

# 1. Logged in User Interactions
## 1.1 View Profile
```mermaid
sequenceDiagram
    actor U as User
    participant P as Profile
    participant DB as Database
    
    %view
    U->>P: viewProfile(user)
    P->>DB: Retrieve profile data
    DB-->>P: Return profile data
    P->>U: Display profile
```
## 1.2 Follow User
```mermaid
sequenceDiagram
    actor U as User
    participant P as Profile
    participant DB as Database

    %follow
    U->>P: followUser(user)
    P->>DB: Update followings
```

## 1.3 Block User
```mermaid   
sequenceDiagram
    actor U as User
    participant P as Profile
    participant DB as Database

    %block
    U->>P: blockUser(user)
    P->>DB: Update block list
```
## 1.4 Report User
```mermaid
sequenceDiagram
    actor U as User
    participant P as Profile
    participant DB as Database

    %report
    U->>P: reportUser(user, reason)
    P->>DB: Log report
```
## 1.5 Select Favorite Game
```mermaid
sequenceDiagram
    actor U as User
    participant P as Profile
    participant DB as Database

    %select fav game
    U->>P: viewProfile()
    P->>DB: setFavoriteGame(index, game)
```
## 1.6 Select Favorite Game Property
```mermaid
sequenceDiagram
    actor U as User
    participant P as Profile
    participant DB as Database

    %select fav property
    U->>P: viewProfile()
    P->>DB: setFavoriteGameProperty(gameProperty, value)
```
## 1.7 Edit Profile Picture
```mermaid 
sequenceDiagram
    actor U as User
    participant P as Profile
    participant DB as Database
   
    %edit profile picture
    U->>P: changeProfilePicture(picture)
    P->>DB: Update profile picture
```
## 1.8 Log out
```mermaid 
sequenceDiagram
    actor U as User
    participant P as Profile
    participant DB as Database
   
    %logout
    U->>P: logOut()
    P-->>U: Confirm logout
```
## 1.9 Change Password
```mermaid
sequenceDiagram
    actor U as User
    participant P as Profile
    participant DB as Database

    %change password
    U->>P: changePassword(password)
    P->>DB: Update password
```
## 1.10 Delete Account
```mermaid
sequenceDiagram
    actor U as User
    participant P as Profile
    participant DB as Database

    %delete account
    U->>P: deleteAccount()
    P->>DB: Remove account data
```

# 2. Guest User Interactions
## 2.1 Register
```mermaid
sequenceDiagram
    actor G as Guest User
    participant S as System
    participant DB as Database

    %register
    G->>S: register(username, email, password)
    S->>DB: Save new user
    DB-->>S: User saved
```
## 2.2 Login
```mermaid
sequenceDiagram
    actor G as Guest User
    participant S as System
    participant DB as Database

    %login
    G->>S: login(username, password)
    S->>DB: Validate user credentials
    DB-->>S: Credentials valid
    S->>G: Login successful
```
## 2.3 Forget Password
```mermaid
sequenceDiagram
    actor G as Guest User
    participant S as System
    participant DB as Database
    participant E as Email System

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

