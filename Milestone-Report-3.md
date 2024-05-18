# CMPE 352 Milestone Report 3
## <u>Group 12</u><br>
## 1. Executive Summary
### 1.1 Summary of the Project
#### 1.1.1 Project Summary

Playlog is a social platform designed for gamers, offering a range of features to enrich the gaming experience and foster community interaction. Serving as a centralized hub, Playlog allows users to explore, catalog, and engage with their favorite video games. Whether you're a casual player or a dedicated enthusiast, Playlog provides an immersive environment with an extensive library of games to discover and connect with fellow gamers.

A standout feature of Playlog is its semantic browsing, allowing users to explore games based on properties like genre, platform, and developer. This approach enhances game exploration by providing deeper insights into the gaming landscape. Additionally, users can participate in the gaming community through features like reviews, ratings, and personalized lists, fostering social interaction and engagement.

Playlog focuses on making gaming easy, safe, and enjoyable for everyone. We follow industry standards to keep your data secure and the platform running smoothly, even during busy times. With Playlog, you get a complete gaming experience that's easy to use, lets you connect with others, and lets you explore games that match your interests.

#### 1.1.2 Current Status

Our current implemented, tested, and deployed version of Verilog satisfies most of the core requirements of Playlog we started with.

- 1.1. User
    - 1.1.1. Registration and Login
        - 1.1.1.1. Guests shall be able to register to the application by providing their email, username, and password.
        - 1.1.1.1.1. Provided email and username shall be unique.
        - 1.1.1.1.2. Provided email shall be valid (i.e., of the form example@gmail.com, example@boun.edu.tr, etc.)
        - 1.1.1.1.3. Provided username shall be at least 8, at most 16 characters.
        - 1.1.1.1.4. Provided username shall only include letters, digits, and underscore.
            1.1.1.1.5. Provided username shall start with a letter.
            1.1.1.1.6. Provided password shall be at least 8, at most 32 characters.
            1.1.1.1.7. Provided password shall include at least 1 lowercase letter, 1 uppercase letter, and 1 digit.
            1.1.1.1.8. Guests shall receive a confirmation email after they enter their email, username, and password for registration.
            1.1.1.1.9. Guests shall click the confirmation link inside the confirmation email they receive to confirm their registration.
            1.1.1.1.10. Guests shall manually log in from the login page after they confirm their registration.

        1.1.1.2. Guests shall be able to log in to the application by providing their email and password.
        1.1.1.3. Logged in users shall be able to log out from the application.
        1.1.1.4. Logged in users shall be able to change their password.
        1.1.1.5. Guests shall be able to reset their password if they are registered and forget their password.
        1.1.1.6. Logged in users shall be able to delete their accounts.

            1.1.1.6.1. The profile page of a deleted account shall not be visible in the application.
            1.1.1.6.2. The reviews made from a deleted account shall be visible in the application, but should not be associated with any user.
            1.1.1.6.3. A guest shall not be able to log in to a deleted account.
            1.1.1.6.4. The username and email of a deleted account shall be freed for another registration.

    1.1.2. User Interaction
        1.1.2.1. Users shall be able to navigate between pages.

            1.1.2.1.1. Users shall be able to navigate to the links (such as popular games, new games, etc.)
            1.1.2.1.2. Users shall be able to navigate to the lists page.
            1.1.2.1.3. Users shall be able to navigate to the games' pages.

        1.1.2.2. Users shall be able to view the lists.

            1.1.2.2.1. Users shall be able to view popular lists made by logged in users and view the number of items in each list.

        1.1.2.3. Users shall be able to view a game.

            1.1.2.3.1. Users shall be able to view reviews made by logged in users ordered by overall likes and filter it by rating.

        1.1.2.4. Users shall be able to view registered users’ profile pages.

            1.1.2.4.1. Users shall be able to view registered users’ username, profile picture, favorite games, favorite game properties (genre, platform, developer, etc.) selected by the registered user, recent games, recent reviews, popular reviews, and friends.
            1.1.2.4.2. Users shall be able to view registered users’ stats which includes the number of games they own, played, currently playing, reviews, and lists.

    1.1.3. Logged in User Interaction
        1.1.3.2. Game Interactions

            1.1.3.2.1. Logged in users shall be able to like a game while it is not liked.
            1.1.3.2.2. Logged in users shall be able to unlike a game while it is liked.
            1.1.3.2.3. Logged in users shall be able to add a game to their playlist while it is not added.
            1.1.3.2.4. Logged in users shall be able to remove a game from their playlist while it is added.
            1.1.3.2.5. Logged in users shall be able to add a game to one of their custom lists.
            1.1.3.2.6. Logged in users shall be able to remove a game from their custom lists.
            1.1.3.2.7. Logged in users shall be able to review a game.

        1.1.3.3. List Interactions

            1.1.3.3.1. Logged in users shall be able to change one of their lists from public to private or vice versa.
            1.1.3.3.2. Logged in users shall be able to create custom lists. 1.1.3.3.3. Logged in users shall be able to change the name of one of their lists. 1.1.3.3.4. Logged in users shall be able to delete one of their lists.

        1.1.3.4. Registered Users’ Profile Page

            1.1.3.4.1. Logged in users shall be able to report other users for hate, toxicity, discrimination, violence, etc.
            1.1.3.4.2. Logged in users shall be able to block other users because of hate, toxicity, discrimination, violence, etc.

        1.1.3.5. Profile Settings

            1.1.3.5.1. Logged in users shall be able to change their profile picture.
            1.1.3.5.2. Logged in users shall be able to select up to a certain number of favorite games.
            1.1.3.5.3. Logged in users shall be able to select up to a certain number of favorites from each class of game properties (genre, platform, developer, etc.).

        1.1.3.6. Friends and Followers

            1.1.3.6.1. Logged in users shall be able to follow other registered users.
            1.1.3.6.2. Logged in users should be able to befriend other registered users.
            1.1.3.6.3. Logged in users shall be able to unfollow other registered users they follow.

        1.1.3.7. Review Interactions

            1.1.3.7.1. Logged in users shall be able to view the reviews of users they follow in the main page.
            1.1.3.7.2. Logged in users should be able to view the reviews of their friends in the main page.
            1.1.3.7.3. Logged in users shall be able to delete their reviews.
            1.1.3.7.4. Logged in users shall be able to edit their reviews.

    1.1.4. Admin Interaction
        1.1.4.1. The admin shall be able to delete user accounts.
        1.1.4.2. The admin shall be able to delete reviews.
        1.1.4.3. The admin shall be able to edit public list names.
        1.1.4.4. The admin shall be able to edit reviews.
        1.1.4.5. The admin shall be able to change users’ profile pictures.
        1.1.4.6. The admin shall be able to ban a registered user for a certain period of time.

1.2. System

    1.2.1 Notifications
        1.2.1.1. System should send notifications to users.

            1.2.1.1.1. System should send a notification when a user receives a follow.
            1.2.1.1.2. System should send a notification when a user gets banned.

    1.2.2. Search
        1.2.2.1 System shall provide close-match search for usernames and lists.
        1.2.2.2 System shall provide exact-match search for games and property values (genre, director, developer, etc.) available in Wikidata API.
    1.2.3. Game Exploration
        1.2.3.1. System should retrieve popular and expected games from IGDB API.
        1.2.3.2. System shall randomly select “Property of the day” features.
        1.2.3.3. System shall retrieve games that were published that day from Wikidata API and display them in the “On this day” section.
    1.2.4 Game Browsing
        1.2.4.1. Games shall have a game logo from IGDB API.
        1.2.4.2. Games shall have a game name, (if exists) one or two alternative names and a short description from Wikidata API.
        1.2.4.3. Games should have longer description, (if available) in-game photos and videos from IGDB API
        1.2.4.4. System shall calculate the overall rating of the game and display.
        1.2.4.5. Games shall have available platforms and e-shop links from Wikidata API.
        1.2.4.6. System shall query properties, retrieve existing ones and display them.

            1.2.4.6.1. Games shall have a subpage for in-game characters including their trivial information.
            1.2.4.6.2. Games shall have a subpage for people worked on the game.
            1.2.4.6.3. Games shall have a sidebar for other available information including genres, critic ratings, developer, publisher, country of origin, Can You Run It link, etc.

    1.2.5. Lists
        1.2.5.1. System shall display popular lists created by registered users.
    1.2.6. Semantic Browsing
        1.2.6.1.System shall support semantic browsing by navigating through game properties.
        1.2.6.2 System shall create (if exists) a short information section for the property and retrieve and list the games that hold that property when the user clicks on the property. 
<!-- We implemented, tested, and deployed all major pieces of our application, Playlog. Our backend includes all important API endpoints that are required for our requirements, including Signup, Follow, Review (Post), and Search. Our backend is dockerized and deployed at <BACKEND_URL>. In our frontend, we implemented almost all our core requirements, including the previously mentioned features but also  -->
### 1.2 Scenarios
Paul Andreas (28) is a Master's student studying industrial engineering. He loves playing strategy games. He heard from a friend that there is a website name Playlog that enables him to navigate through games, like them, write reviews and read other people's reviews.

1. Paul enters the website and the `main page` of the website welcomes him. He directly clicks the `sign up` button.
2. He enters his username, password, and mail address. He logs in from the login page.
3. He searched from the `search box` Endless Legend, which he heard about from a friend. He clicked the name of the game and He is directed to the `page of the game`.
4. He have read some `popular reviews` and `recent reviews` about Endless Legend.
5. Then he clicked the `genre`of the game which is 4X.
6. Among some top rated games in this genre, he've seen Endless Space 2, which is one is favorite games.
7. He clicked the name of the game, then he wrote a review about the game and gave a rating.
8. Before leaving the website, he returned to `main page` and looked at some `popular games`.
9. Satisfied with the website, he logged out and quit the website.

### 1.3 URLs and Documentation
#### 1.3.1 [Github Repository](https://github.com/bounswe/bounswe2024group12)
#### 1.3.2 IT SHOULD BE UPDATED (relese tag)
#### 1.3.3 [Application Deployement Link](http://165.22.85.172:3000/home)
#### 1.3.4 APK LINK (MOBILE TEAM SHOULD ADD THIS)
#### 1.3.5 The documented API(I THINK WE'LL USE SWAGGER BUT NOT SURE)
#### 1.3.6 [Software Requirements Specifications](https://github.com/bounswe/bounswe2024group12/wiki/Requirements) Some of them might be deleted or converted to should.
#### 1.3.7 Final Design Diagrams
##### 1.3.7.1 [Use Case Diagram](https://lucid.app/documents/view/cea13d55-e07c-4406-8b9f-6c25fe06d278)
##### 1.3.7.2 [Class Diagram](https://lucid.app/lucidchart/7a24db6e-4759-44b3-867b-413777a66639/view)
##### 1.3.7.2 [Sequence Diagrams](https://github.com/bounswe/bounswe2024group12/wiki/Sequence-Diagrams)
#### 1.3.8 [Project Plan](https://github.com/bounswe/bounswe2024group12/wiki/Project-Plan)
 
### 1.4. Instructions to Deploy (NOT SURE WHERE IT IS)
### 1.5. Any information we may need to test your application (such as specific username, passwords, communities, etc.)

### 1.6 Challenges Encountered
The greatest challenge for our team was trying to accomplish a lot of thing in a very short time. We hadn't implemented most of the features by Milestone 2 and we had only 2 weeks to finish all the work. At that point we partitioned our remaining tasks and sacrificed some of them in order to obtain an incomplete but consistantly operating project.

Another challenge we faced was the time period we implemented most of our features was the busiest time of the terms for all of our team members. Everyone had other responsibilities, therefore most of the work was done at the last minutes. As a result, lack of communications detriment our workflow and some task are done by people other than the original ones that is assigned to task.

### 1.7 Lessons Learned (Reflections)
The prime lesson we learned is that communication and organization is the heart of the teamwork and collaborative projects. We suffer the most from the lack of organization, which leaded to reluctance in some of our teammates. Therefore the most important part of such projects which involves many people requires prior plan and organization.

Effective communication channels between teammates and teams are also a key factor in achieving successful results in such projects. When there is lack of communication between teammates, the tension and unproductivity starts to emerge. Therefore we learned that in projects with such number of teammates, communication is fundamental.

## 2. Contributions by Team Members
### 2.1 Yusuf Aygün
#### 2.1.1 Contributions
| Contribution | Issue Link | GitHub Link |
| -- | -- | -- |
#### 2.1.2 GitHub Links
##### 2.1.2.1 their 3 most important issues
##### 2.1.2.2 their 3 most important PRs
##### 2.1.2.3 their wiki documentation
[Yusuf Aygun](https://github.com/bounswe/bounswe2024group12/wiki/Yusuf-Aygun)
#### 2.1.3 Descriptions of third-party APIs and the API functions
#### 2.1.4 Description of unit tests
#### 2.1.5 Description of other significant work
#### 2.1.6 Challenges faced during the implementation and corresponding solutions

### 2.2 Ahmet Bayır
#### 2.2.1 Contributions
| Contribution | Issue Link | GitHub Link |
| -- | -- | -- |
#### 2.2.2 GitHub Links
##### 2.2.2.1 their 3 most important issues
##### 2.2.2.2 their 3 most important PRs
##### 2.2.2.3 their wiki documentation
#### 2.2.3 Descriptions of third-party APIs and the API functions
#### 2.2.4 Description of unit tests
#### 2.2.5 Description of other significant work
#### 2.2.6 Challenges faced during the implementation and corresponding solutions

### 2.3 Mehmet Batuhan Cok
#### 2.3.1 Contributions
| Contribution | Issue Link | GitHub Link |
| -- | -- | -- |
#### 2.3.2 GitHub Links
##### 2.3.2.1 their 3 most important issues
##### 2.3.2.2 their 3 most important PRs

##### 2.3.2.3 their wiki 
- [Mehmet Batuhan Çok](https://github.com/bounswe/bounswe2024group12/wiki/Mehmet-Batuhan-Cok)
#### 2.3.3 Descriptions of third-party APIs and the API functions
#### 2.3.4 Description of unit tests
#### 2.3.5 Description of other significant work
#### 2.3.6 Challenges faced during the implementation and corresponding solutions

### 2.4 Ahmet Fırat Gamsiz
#### 2.4.1 Contributions
| Contribution | Issue Link | PR Link | Commit Link |
| -- | -- | -- | -- |
| I implemented property page. I created PropertyCard, GamesCard and NotExistCard for the page. I wrote CSS files for the cards' UI. I wrote endpoint connections and handled missing fields on response  | [186](https://github.com/bounswe/bounswe2024group12/issues/186) | [187](https://github.com/bounswe/bounswe2024group12/pull/187) | | |
| I implemented user page. I implemented user details card that displays user information. I implemented multiple tabs including details, lists, games, reviews, followers that display relevent information. I wrote CSS files for all cards. I wrote endpoint connections. | [193](https://github.com/bounswe/bounswe2024group12/issues/193) |[213](https://github.com/bounswe/bounswe2024group12/pull/213)| | | 
| I wrote unit tests for login and sign up. |[197](https://github.com/bounswe/bounswe2024group12/issues/197) |[199](https://github.com/bounswe/bounswe2024group12/pull/199) | |
| I implemented follow functionality in both backend and frontend.|[209](https://github.com/bounswe/bounswe2024group12/issues/209) |[211](https://github.com/bounswe/bounswe2024group12/pull/211) | | 
| I wrote unit tests for follow functions. |[219](https://github.com/bounswe/bounswe2024group12/issues/219) | |[ce1d693](https://github.com/bounswe/bounswe2024group12/commit/ce1d69353d6fea1f277dd3249abb9dce407ecc0d) |
| I changed hardcoded endpoint urls to be retrieved from environment files for both frontend and backend and made ports to be modified within environment files. I made research and experimentation on deployment automatization and. |[185](https://github.com/bounswe/bounswe2024group12/issues/185)|[201](https://github.com/bounswe/bounswe2024group12/pull/201) | | |
| I made necessary changes on Arda's review functions to get them working. I add three more endpoints and did bug fixes with Isil | [200](https://github.com/bounswe/bounswe2024group12/issues/200), [246](https://github.com/bounswe/bounswe2024group12/issues/246) | |[6b17db1](https://github.com/bounswe/bounswe2024group12/commit/6b17db1221d9e339a361c2c41c206cee746f67fa) |
| I cleared out UI of game page before demo. |[244](https://github.com/bounswe/bounswe2024group12/issues/244)||[844c939](https://github.com/bounswe/bounswe2024group12/commit/844c9394243a5c6d9da3815019312d1960401777)||
| I made all invalid URLs lead to 404 page |[195](https://github.com/bounswe/bounswe2024group12/issues/195)||[18bff3e](https://github.com/bounswe/bounswe2024group12/commit/19bff3ea298b40c0b4de00572c7354718cab88ad)|
| I fixed many bugs in different functions. Most of them didn't require an issue, you may check them from "dev" branch commit history |[198](https://github.com/bounswe/bounswe2024group12/issues/198), [245](https://github.com/bounswe/bounswe2024group12/issues/245) | | |
| I deployed the app on DigitalOcean |[238](https://github.com/bounswe/bounswe2024group12/issues/238) | |[PlayLog](http://165.22.85.172:3000/) |
#### 2.4.2 GitHub Links
##### 2.4.2.1 their 3 most important issues
| Contribution | Issue Link |
| -- | -- |
| Follow Functionality | [#209](https://github.com/bounswe/bounswe2024group12/issues/209)|
| Implemented user page and functionality | [#193](https://github.com/bounswe/bounswe2024group12/issues/193) |
| Implement property page | [#186](https://github.com/bounswe/bounswe2024group12/issues/186) |

##### 2.4.2.2 their 3 most important PRs
| Contribution | PR Link |
| -- | -- |
| Implemented user page UI, connected properly functioning "follow" endpoints, other endpoints are connected but needed small adjustments  | [#213](https://github.com/bounswe/bounswe2024group12/pull/213) |
| Implemented "follow" endpoints: follow, unfollow, get_followers, get_following, get_follower_count, get_following_count. Also implemented user_check| [#211](https://github.com/bounswe/bounswe2024group12/pull/211) |
| Implemented property page UI, connected to endpoints and done error handling, made all games navigate to their page | [#187](https://github.com/bounswe/bounswe2024group12/pull/187)|
##### 2.4.2.3 their wiki documentation
[Ahmet Firat Gamsiz](https://github.com/bounswe/bounswe2024group12/wiki/Ahmet-Firat-Gamsiz)
#### 2.4.3 Descriptions of third-party APIs and the API functions
<u>signup</u> : Registers user to our user database.
```
request={
    "username": "oguzkagnici", 
    "email": "oguzkagnici@gmail.com", 
    "password": "sAfepass1234"
}
```
```
response={
    "success": true,
    "message": "User created successfully",
    "username": "oguzkagnici",
    "email": "oguzkagnici@gmail.com",
    "password": "pbkdf2_sha256$720000$XWKglPdO3agRwhJqcmfnMU$d+h67irsU2E9mCYsVbqAOsCrc1mLA61sDSGbuZfKTTk="
}
```
<u>login</u> : Checks user exists and given password is correct.
```
request={
  "email": "oguzkagnici@gmail.com",
  "password": "sAfepass1234"
}
```
```
response={
  "success": true,
  "message": "Login successful",
  "username": "oguzkagnici",
  "token": "dummy-token"
}
```
<u>follow_user</u> : Saves follower, followee pair in database.
```
request={
    "username": "oguzkagnici", 
    "followed_user": "ahmetfirat"
}
```
```
response={
    "message": "User followed successfully", 
    "success": true
}
```
<u>unfollow_user</u> : Removes follower, followee pair from database
```
request={
    "username": "oguzkagnici", 
    "followed_user": "ahmetfirat"
}
```
```
response={
    "message": "User unfollowed successfully", 
    "success": true
}
```
<u>user-followers-list</u> : Returns follower list of given user
```
request={
    "username": "ahmetfirat"
}
```
```
response={
    "followers": ["sonersoner", "ceyoceyo", "oguzkagnici"]
}
```
<u>user-following-list</u> : Returns followee list of given user
```
request={
    "username": "ahmetfirat"
}
```
```
response={
    "following": ["sonersoner"]
}
```
<u>is-following</u> : Checks a follower, followee pair exists in database
```
request={
    "username": "oguzkagnici", 
    "followed_user": "ahmetfirat"
}
```
```
response={
    "is_following": false
}
```
<u>user-check</u> : Checks an user exists in user database
```
request={
    "username": "ahmetfirat"
}
```
```
response={
    "exists": true
}
```
<u>user-details</u> : Returns user's number of games liked, reviews, followers and followees (liking games is not implemented so it always returns 2)
```
request={
    "username": "sonersoner"
}
```
```
response={
    "gamesLiked": 2, 
    "reviewCount": 4, 
    "followers": 1, 
    "following": 1
}
```
<u>recent-reviews-game</u> : Returns recent reviews (7 days) for a game 
```
request={
    "game": "rocket-league"
}
```
```
response={
  "reviews": [
    {
      "id": 3,
      "game_slug": "rocket-league",
      "user_id": 2,
      "rating": 5,
      "text": "This is a very interesting game. I recommend.",
      "likes": 9,
      "creationDate": "2024-05-17T02:50:47.569Z",
      "lastEditDate": "2024-05-17T07:07:37.491Z",
      "user": "sonersoner"
    },
    {
      "id": 18,
      "game_slug": "rocket-league",
      "user_id": 4,
      "rating": 0,
      "text": "Great game!",
      "likes": 0,
      "creationDate": "2024-05-17T06:16:13.353Z",
      "lastEditDate": "2024-05-17T06:16:13.353Z",
      "user": "ardayalcindag"
    },
    {
      "id": 19,
      "game_slug": "rocket-league",
      "user_id": 5,
      "rating": 2,
      "text": "I have been playing for three hundred hours and and it is kinda boring.",
      "likes": 4,
      "creationDate": "2024-05-17T06:42:47.489Z",
      "lastEditDate": "2024-05-17T18:39:23.213Z",
      "user": "destroyer33"
    },
    {
      "id": 21,
      "game_slug": "rocket-league",
      "user_id": 1,
      "rating": 3,
      "text": "i made my mind",
      "likes": 18,
      "creationDate": "2024-05-17T07:01:40.267Z",
      "lastEditDate": "2024-05-17T19:47:50.337Z",
      "user": "ahmetfirat"
    }
  ]
}
```
<u>popular_reviews_game</u> : Returns popular reviews (liked more than 5 times) for a game
```
request={
  "game": "rocket-league"
}
```
```
response={
  "reviews": [
    {
      "id": 3,
      "game_slug": "rocket-league",
      "user_id": 2,
      "rating": 5,
      "text": "This is a very interesting game. I recommend.",
      "likes": 9,
      "creationDate": "2024-05-17T02:50:47.569Z",
      "lastEditDate": "2024-05-17T07:07:37.491Z",
      "user": "sonersoner"
    },
    {
      "id": 21,
      "game_slug": "rocket-league",
      "user_id": 1,
      "rating": 3,
      "text": "i made my mind",
      "likes": 18,
      "creationDate": "2024-05-17T07:01:40.267Z",
      "lastEditDate": "2024-05-17T19:47:50.337Z",
      "user": "ahmetfirat"
    }
  ]
}
```
<u>user-all-review</u> : Returns all reviews of an user
```
request={
  "username": "sonersoner"
}
```
```
response={
  "reviews": [
    {
      "id": 1,
      "game_slug": "celeste",
      "user_id": 2,
      "rating": 4,
      "text": "helo",
      "likes": 4,
      "creationDate": "2024-05-17T02:17:29.033Z",
      "lastEditDate": "2024-05-17T07:41:50.963Z",
      "user": "sonersoner"
    },
    {
      "id": 3,
      "game_slug": "rocket-league",
      "user_id": 2,
      "rating": 5,
      "text": "This is a very interesting game. I recommend.",
      "likes": 9,
      "creationDate": "2024-05-17T02:50:47.569Z",
      "lastEditDate": "2024-05-17T07:07:37.491Z",
      "user": "sonersoner"
    },
    {
      "id": 6,
      "game_slug": "the-password-game",
      "user_id": 2,
      "rating": 3,
      "text": "no bello",
      "likes": 4,
      "creationDate": "2024-05-17T03:15:01.066Z",
      "lastEditDate": "2024-05-17T12:49:21.234Z",
      "user": "sonersoner"
    },
    {
      "id": 9,
      "game_slug": "civilization-ii",
      "user_id": 2,
      "rating": 0,
      "text": "Hello world, I really enjoyed this game! I wanted let you know that I like this game wuhu!",
      "likes": 0,
      "creationDate": "2024-05-17T04:21:49.648Z",
      "lastEditDate": "2024-05-17T04:21:49.648Z",
      "user": "sonersoner"
    }
  ]
}
```




#### 2.4.4 Description of unit tests
I have written two sets of unit tests. I didn't write unit tests for some specific cases which I handled at frontend.

**Sign up and Login**
First set is for sign up and login functions.

<u>Test setup</u>: Registers a valid user (test_user) to database.

<u>test_unique_email</u>: Tries to register with unique username but same email as test_user. Expected behavior is response having 400 status code.

<u>test_unique_username</u>: Tries to register with unique email but same username as test_user. Expected behavior is response having 400 status code.

<u>test_successful_signup</u>: Tries to register with unique email and username.Expected behavior is response having 201 status code.

<u>test_login_valid_credentials</u>: Tries to login with test_user's correct information. Expected behavior is response having 200 status code and a token.

<u>test_login_invalid_credentials</u>: Tries to login with test_user's correct email and  incorrect password. Expected behavior is response having 401 status code and not having a token.

**Follow and Unfollow**
Second set is for follow functionality.

<u>Test setup</u>: First test uses a setup that has two registered users. Others' setup has three registered user. user_one follows user_two.

<u>test_follow_user_success</u>: Tries to follow user_two as user_one. Expected behavior is response having 200 status code, "User followed successfully" message, and True boolean as success.

<u>test_unfollow_user_success</u>: Tries to unfollow user_one as user_two. Expected behavior is response having 200 status code, "User unfollowed successfully" message, and True boolean as success.

<u>test_get_following_user_success</u>: Tries to retrieve followee list of user_one. Expected behavior is response having 200 status code and {'following': ['user-two']} as json.

<u>test_get_followers_user_success</u>: Tries to retrieve follewer list of user_two. Expected behavior is response having 200 status code and {'followers': ['user-one']} as json. (Note: last two tests' username were switched in the code and empty list was expected but it works this way too.)

<u>test_get_following_user_empty</u>: Tries to retrieve followee list of user_three. Expected behavior is response having 200 status code and {'following': []} as json.

<u>test_get_followers_user_empty</u>: Tries to retrieve follower list of user_three. Expected behavior is response having 200 status code and {'followers': []} as json.

<u>test_is_following_success</u>: Checks user_one follows user_two. Expected behavior is response having 200 status code and {'is_following': True} as json.

<u>test_is_following_failure</u>: Checks user_two follows user_one. Expected behavior is response having 200 status code and {'is_following': False} as json.

<u>test_user_check_success</u>: Checks user_one exists. Expected behavior is response having 200 status code and {'exists': True} as json.

<u>test_user_check_failure</u>: Checks user_four exists. Expected behavior is response having 200 status code and {'exists': False} as json.

<u>test_user_details_success</u>: Tries to retrieve user_one details. Expected behavior is response having 200 status code and {'gamesLiked': 2, 'reviewCount': 3, 'followers': 0, 'following': 1} as json.

<u>test_user_details_empty</u> Tries to retrieve user_three details. Expected behavior is response having 200 status code and {'gamesLiked': 2, 'reviewCount': 3, 'followers': 0, 'following': 0} as json. (Note: last two sets were implemented before review functionality implemented and review count was always returning 3.)

- I didn't write unit tests for my part in review functions. Arda had the main responsibility of those functions.

#### 2.4.5 Description of other significant work
I was unofficially responsible for team coordination. I spent a great amount of time for this task. I coordinated tasks across team members in many occasions. I helped team members to fix problems they had, clarified their confusions about project and tasks. I reviewed many issues and PRs, gave comment and feedbacks on the work done.

#### 2.4.6 Challenges faced during the implementation and corresponding solutions
I had two main challenges in this milestone. First one was about not being proficient in Django. Since I was in front-end team and my previous work was more related to that I knew very little about Django (only my experience from milestone 2). When I faced a bug that doesn't have a clear log I had to spent too much time to fix because I didn't know where to look and they were always too simple to fix if I knew where to look first. I didn't had a chance to find a solution but there might be better loggers or debuggers to faciliate the workflow. 
My second challenge was getting things done by team members. Some of our team members took responsibility for some tasks but they were not able to fully complete them or there were some leftover parts (like connecting backend to front). I don't like things to be incomplete, so as a solution I took over those tasks to get the app properly working. That means I had to allocate much more time than I was supposed to do.

### 2.5 Isil Su Karakuzu
#### 2.5.1 Contributions
| Contribution | Issue Link | GitHub Link |
| -- | -- | -- |
#### 2.5.2 GitHub Links
##### 2.5.2.1 their 3 most important issues
##### 2.5.2.2 their 3 most important PRs
##### 2.5.2.3 their wiki documentation
#### 2.5.3 Descriptions of third-party APIs and the API functions
#### 2.5.4 Description of unit tests
#### 2.5.5 Description of other significant work
#### 2.5.6 Challenges faced during the implementation and corresponding solutions

### 2.6 Taha Ensar Kukul
#### 2.6.1 Contributions
| Contribution | Issue Link | GitHub Link |
| -- | -- | -- |

#### 2.6.2 GitHub Links
##### 2.6.2.1 their 3 most important issues
- [#129](https://github.com/bounswe/bounswe2024group12/issues/129)
- [#138](https://github.com/bounswe/bounswe2024group12/issues/138)
- [#115](https://github.com/bounswe/bounswe2024group12/issues/115)
##### 2.6.2.2 their 3 most important PRs
- [#182](https://github.com/bounswe/bounswe2024group12/pull/182)
- [#231](https://github.com/bounswe/bounswe2024group12/pull/231)
- [#156](https://github.com/bounswe/bounswe2024group12/pull/156)
##### 2.6.2.3 their wiki documentation
- [Taha Ensar Kukul](https://github.com/bounswe/bounswe2024group12/wiki/Taha-Ensar-Kukul)
#### 2.6.3 Descriptions of third-party APIs and the API functions
#### 2.6.4 Description of unit tests
#### 2.6.5 Description of other significant work
#### 2.6.6 Challenges faced during the implementation and corresponding solutions

### 2.7 Soner Kuyar
#### 2.7.1 Contributions
| Contribution | Issue Link | GitHub Link |
| --  | -- | -- |
| I implemented both the dynamic backend and frontend part of the Advanced Search of the web app.I navigated to the property page with the state of selected-property and key to help Ahmet Fırat to fetch. Beside the functionality of the search with filtering, I also implemented the debouncing and atomicfunction ensure a smooth and interactive searching experience  | -- | -- |
|I made design refinements, wrote common components like loader, Card, Interactive card for the frontend team | -- | -- |
#### 2.7.2 GitHub Links
##### 2.7.2.1 their 3 most important issues
##### 2.7.2.2 their 3 most important PRs
##### 2.7.2.3 their wiki documentation
#### 2.7.3 Descriptions of third-party APIs and the API functions
#### 2.7.4 Description of unit tests
#### 2.7.5 Description of other significant work
#### 2.7.6 Challenges faced during the implementation and corresponding solutions

### 2.8 Asya Su Sen
#### 2.8.1 Contributions
| Contribution | Issue Link | PR Link | Commit Link |
| I implemented the main page front-end which includes: game of the day component, main page game lists for popular and new games. | [132](https://github.com/bounswe/bounswe2024group12/issues/132) | [206](https://github.com/bounswe/bounswe2024group12/pull/206) | [ab79812](https://github.com/bounswe/bounswe2024group12/commit/ab79812cf790b50a2678c75ff00ff8269791ea7a), [8d21359](https://github.com/bounswe/bounswe2024group12/commit/8d21359d80bb1ea508d7669486cc8711d30419cc), [4dfb9a2](https://github.com/bounswe/bounswe2024group12/commit/4dfb9a2156d06d3ead71a97e165fa1a9d7c60ea8),[9ce8a74](https://github.com/bounswe/bounswe2024group12/commit/9ce8a745c1cfacc5327fec2ffbe4135a6f4209d4), [81a6d41](https://github.com/bounswe/bounswe2024group12/commit/81a6d41957c4580e651655aa83212ce39a9c9f62), |
| I implemented the front-end for reviews which includes: review box component, review lists for recent and popular reviews. | [207](https://github.com/bounswe/bounswe2024group12/issues/207) | [208](https://github.com/bounswe/bounswe2024group12/pull/208/files) | [6cf5866](https://github.com/bounswe/bounswe2024group12/commit/6cf5866d2fd29ee4eeccdd1f054a89e201fad0f4), [6746f09](https://github.com/bounswe/bounswe2024group12/commit/6746f0902ad55566791377fb3de5df8fa4d5e7ee), |
| I implemented the game page front-end which includes: game info, tab component ( characters tab, game tab, reviews tab). | [136](https://github.com/bounswe/bounswe2024group12/issues/136) | [206](https://github.com/bounswe/bounswe2024group12/pull/206), [208](https://github.com/bounswe/bounswe2024group12/pull/208/files) | [82acf8a](https://github.com/bounswe/bounswe2024group12/commit/82acf8a842f45cac1c1195f8609348124e5bbe45), [f968ceb](https://github.com/bounswe/bounswe2024group12/commit/f968cebd6e92143c40d28b191fa8974483d4953a), [11d1371](https://github.com/bounswe/bounswe2024group12/commit/11d13717621ce3c64e81a95d0679f9b0721f0500), [850e5b4](https://github.com/bounswe/bounswe2024group12/commit/850e5b46f6e530318beb688a5102c7858b6cf126) |
| I updated the menu to navigate to different parts of the site. | (requested 5 hours before demo so no issue due to time urgency) | -- | [eeefc40](https://github.com/bounswe/bounswe2024group12/commit/eeefc4048a08a3daaf6eb8a6dd2b736a0d99c31d), [34c60ea](https://github.com/bounswe/bounswe2024group12/commit/34c60eabe720a3f8b506e88be152420b6273e43d) |
| Addded connections to the property page for each game info component | (requested 5 hours before demo so no issue due to time urgency) | -- | [8355878](https://github.com/bounswe/bounswe2024group12/commit/8355878ab6bec1b9575d4beacd3e18984a009bd8) |


| -- | -- | -- |
#### 2.8.2 GitHub Links
##### 2.8.2.1 their 3 most important issues
##### 2.8.2.2 their 3 most important PRs
##### 2.8.2.3 their wiki documentation
#### 2.8.3 Descriptions of third-party APIs and the API functions
#### 2.8.4 Description of unit tests
#### 2.8.5 Description of other significant work
#### 2.8.6 Challenges faced during the implementation and corresponding solutions

### 2.9 Orhan Unuvar
#### 2.9.1 Contributions
| Contribution | Issue Link | GitHub Link |
| -- | -- | -- |
#### 2.9.2 GitHub Links
##### 2.9.2.1 their 3 most important issues
- https://github.com/bounswe/bounswe2024group12/issues/129
- https://github.com/bounswe/bounswe2024group12/issues/138
##### 2.9.2.2 their 3 most important PRs
- https://github.com/bounswe/bounswe2024group12/pull/155
- https://github.com/bounswe/bounswe2024group12/pull/232
##### 2.9.2.3 their wiki documentation
- https://github.com/bounswe/bounswe2024group12/wiki/Orhan-Unuvar
#### 2.9.3 Descriptions of third-party APIs and the API functions
#### 2.9.4 Description of unit tests
#### 2.9.5 Description of other significant work
- Implemented component <>
- 
#### 2.9.6 Challenges faced during the implementation and corresponding solutions

### 2.10 Arda Yalcindag
#### 2.10.1 Contributions
| Contribution | Issue Link | GitHub Link |
| -- | -- | -- |
#### 2.10.2 GitHub Links
##### 2.10.2.1 their 3 most important issues
* https://github.com/bounswe/bounswe2024group12/issues/200
##### 2.10.2.2 their 3 most important PRs
##### 2.10.2.3 their wiki documentation
#### 2.10.3 Descriptions of third-party APIs and the API functions
#### 2.10.4 Description of unit tests
#### 2.10.5 Description of other significant work
#### 2.10.6 Challenges faced during the implementation and corresponding solutions
```