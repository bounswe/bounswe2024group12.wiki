# <strong>Glossary</strong>

- Application: Unnamed social and semantic game cataloging service.
- User: A person who uses the application, i.e., a guest or logged in user.
- Account: An email, username, password triple that allows registered user data (reviews, likes, friends, etc.) to be stored in the application database.
- Registered user: A user who has a registered account in the application.
- Unregistered user: A user who doesn’t have a registered account in the application.
- Logged in user: A registered user who is also logged in to the application.
- Guest user/Guest: A registered or unregistered user who is not logged in to the application.
- Administrator/Admin: A special user that has all the functionality of a logged in user, but can also manipulate other registered users’ accounts and reviews.
- Review: A numeric rating from 0.0 to 5.0 with an optional comment a logged in user gives for a game under the game’s review page.
- Game: A video game.
- Playlist: The default list of a registered user.
- Block: A body of user interface on an application page.
- Game property: A genre, platform, developer, publisher, director, composer, voice actor, or character.
- Exact-match search: Search for one-to-one string match (case-insensitive) for selected property or game.
- Close-match search: Search for closest five matches for usernames and lists.

# Requirements
## <summary><strong>Functional</strong></summary>

<details>
<summary><strong>1.1. User</strong></summary>

* <summary><strong>1.1.1. Registration and Login</strong></summary>

  * 1.1.1.1. Guests shall be able to register to the application by providing their email, username, and password.<br>
      > 1.1.1.1.1. Provided email and username shall be unique.<br>
      > 1.1.1.1.2. Provided email shall be valid (i.e., of the form [example@gmail.com](mailto:example@gmail.com), [example@boun.edu](mailto:example@school.edu).tr, etc.)<br>
      > 1.1.1.1.3. Provided username shall be at least 8, at most 16 characters.<br>
      > 1.1.1.1.4. Provided username shall only include letters, digits, and underscore.<br>
      > 1.1.1.1.5. Provided username shall start with a letter.<br>
      > 1.1.1.1.6. Provided password shall be at least 8, at most 32 characters.<br>
      > 1.1.1.1.7. Provided password shall include at least 1 lowercase letter, 1 uppercase letter, and 1 digit.<br>
      > 1.1.1.1.8. Guests shall receive a confirmation email after they enter their email, username, and password for registration.<br>
      > 1.1.1.1.9. Guests shall click the confirmation link inside the confirmation email they receive to confirm their registration.<br>
      > 1.1.1.1.10. Guests shall manually log in from the login page after they confirm their registration.<br>
  * 1.1.1.2. Guests shall be able to log in to the application by providing their email and password.<br>
  * 1.1.1.3. Logged in users shall be able to log out from the application.<br>
  * 1.1.1.4. Logged in users shall be able to change their password.<br>
  * 1.1.1.5. Guests shall be able to reset their password if they are registered and forget their password.<br>
  * 1.1.1.6. Logged in users shall be able to delete their accounts.<br>
    > 1.1.1.6.1. The profile page of a deleted account shall not be visible in the application.<br>
    > 1.1.1.6.2. The reviews made from a deleted account shall be visible in the application, but should not be associated with any 
user.<br>
    > 1.1.1.6.3. A guest shall not be able to log in to a deleted account.<br>
    > 1.1.1.6.4. The username and email of a deleted account shall be freed for another registration.<br>

* <summary><strong>1.1.2. User Interaction </strong></summary>

  * 1.1.2.1. Users shall be able to navigate between pages.<br>
    > 1.1.2.1.1. Users shall be able to navigate to the links (such as popular games, new games, etc.)<br>
    > 1.1.2.1.2. Users shall be able to navigate to the lists page.<br>
    > 1.1.2.1.3. Users shall be able to navigate to the games' pages.<br>
  * 1.1.2.2. Users shall be able to view the lists.<br>
    > 1.1.2.2.1. Users shall be able to view popular lists made by logged in users and view the number of items in each list.<br>
  * 1.1.2.3. Users shall be able to view a game.<br>
    > 1.1.2.3.1. Users shall be able to view reviews made by logged in users ordered by overall likes and filter it by rating.<br>
  * 1.1.2.4. Users shall be able to view registered users’ profile pages.<br>
    > 1.1.2.4.1. Users shall be able to view registered users’ username, profile picture, favorite games, favorite game properties (genre, platform, developer, etc.) selected by the registered user, recent games, recent reviews, popular reviews, and friends.<br>
    > 1.1.2.4.2. Users shall be able to view registered users’ stats which includes the number of games they own, played, currently playing, reviews, and lists.<br>

* <summary><strong>1.1.3. Logged in User Interaction</strong></summary>
 
  * 1.1.3.2. Game Interactions<br>
    > 1.1.3.2.1. Logged in users shall be able to like a game while it is not liked.<br>
    > 1.1.3.2.2. Logged in users shall be able to unlike a game while it is liked.<br>
    > 1.1.3.2.3. Logged in users shall be able to add a game to their playlist while it is not added.<br>
    > 1.1.3.2.4. Logged in users shall be able to remove a game from their playlist while it is added.<br>
    > 1.1.3.2.5. Logged in users shall be able to add a game to one of their custom lists.<br>
    > 1.1.3.2.6. Logged in users shall be able to remove a game from their custom lists.<br>
    > 1.1.3.2.7. Logged in users shall be able to review a game.<br>
  * 1.1.3.3. List Interactions<br>
    > 1.1.3.3.1. Logged in users shall be able to change one of their lists from public to private or vice versa.<br>
    > 1.1.3.3.2. Logged in users shall be able to create custom lists.
    > 1.1.3.3.3. Logged in users shall be able to change the name of one of their lists.
    > 1.1.3.3.4. Logged in users shall be able to delete one of their lists.
  * 1.1.3.4. Registered Users’ Profile Page<br>
    > 1.1.3.4.1. Logged in users shall be able to report other users for hate, toxicity, discrimination, violence, etc.<br>
    > 1.1.3.4.2. Logged in users shall be able to block other users because of hate, toxicity, discrimination, violence, etc.<br>
  * 1.1.3.5. Profile Settings<br>
    > 1.1.3.5.1. Logged in users shall be able to change their profile picture.<br>
    > 1.1.3.5.2. Logged in users shall be able to select up to a certain number of favorite games.<br>
    > 1.1.3.5.3. Logged in users shall be able to select up to a certain number of favorites from each class of game properties (genre, platform, developer, etc.).<br>
  * 1.1.3.6. Friends and Followers<br>
    > 1.1.3.6.1. Logged in users shall be able to follow other registered users.<br>
    > 1.1.3.6.2. Logged in users should be able to befriend other registered users.<br>
    > 1.1.3.6.3. Logged in users shall be able to unfollow other registered users they follow.<br>
  * 1.1.3.7. Review Interactions<br>
    > 1.1.3.7.1. Logged in users shall be able to view the reviews of users they follow in the main page.<br>
    > 1.1.3.7.2. Logged in users should be able to view the reviews of their friends in the main page.<br>
    > 1.1.3.7.3. Logged in users shall be able to delete their reviews.<br>
    > 1.1.3.7.4. Logged in users shall be able to edit their reviews.

* <summary><strong>1.1.4. Admin Interaction</strong></summary>
 
    * 1.1.4.1. The admin shall be able to delete user accounts.<br>
    * 1.1.4.2. The admin shall be able to delete reviews.<br>
    * 1.1.4.3. The admin shall be able to edit public list names.<br>
    * 1.1.4.4. The admin shall be able to edit reviews.<br>
    * 1.1.4.5. The admin shall be able to change users’ profile pictures.<br>
    * 1.1.4.6. The admin shall be able to ban a registered user for a certain period of time.<br>


</details>




<details>
<summary><strong>1.2. System</strong></summary>

* <summary><strong>1.2.1 Notifications</strong></summary>

  * 1.2.1.1. System should send notifications to users. <br>
    > 1.2.1.1.1. System should send a notification when a user receives a follow.<br>
    > 1.2.1.1.2. System should send a notification when a user gets banned. <br>
* <summary><strong>1.2.2. Search</strong></summary>

  * 1.2.2.1 System shall provide close-match search for usernames and lists.<br>
  * 1.2.2.2 System shall provide exact-match search for games and property values (genre, director, developer, etc.) available in Wikidata API.<br>

* <summary><strong>1.2.3. Game Exploration</strong></summary>

  * 1.2.3.1. System should retrieve popular and expected games from IGDB API. <br>
  * 1.2.3.2. System shall randomly select “Property of the day” features. <br>
  * 1.2.3.3. System shall retrieve games that were published that day from Wikidata API and display them in the “On this day” section. <br>

* <summary><strong>1.2.4 Game Browsing</strong></summary>

  * 1.2.4.1. Games shall have a game logo from IGDB API. <br>
  * 1.2.4.2. Games shall have a game name, (if exists) one or two alternative names and a short description from Wikidata API. <br>
  * 1.2.4.3. Games should have longer description, (if available) in-game photos and videos from IGDB API <br>
  * 1.2.4.4. System shall calculate the overall rating of the game and display.<br>
  * 1.2.4.5. Games shall have available platforms and e-shop links from Wikidata API.<br>
  * 1.2.4.6. System shall query properties, retrieve existing ones and display them. <br>
    > 1.2.4.6.1. Games shall have a subpage for in-game characters including their trivial information. <br>
    > 1.2.4.6.2. Games shall have a subpage for people worked on the game. <br>
    > 1.2.4.6.3. Games shall have a sidebar for other available information including genres, critic ratings, developer, publisher, country of origin, Can You Run It link, etc. <br>

* <summary><strong>1.2.5. Lists</strong></summary>

  * 1.2.5.1. System shall display popular lists created by registered users. <br>

* <summary><strong>1.2.6. Semantic Browsing</strong></summary>

  * 1.2.6.1.System shall support semantic browsing by navigating through game properties. <br>
  * 1.2.6.2 System shall create (if exists) a short information section for the property and retrieve and list the games that hold that property when the user clicks on the property. <br>


</details>



## <summary><strong>Non-Functional</strong></summary>

<details>
<summary><strong>2.1. Usability</strong></summary>

   *  2.1.1. The application shall have an intuitive user interface with clear navigation paths and interactive elements.  <br>

   *  2.1.2. Users shall be able to easily find and access all essential features and functionalities within the application. <br>

   *  2.1.3. The application shall provide informative feedback to users for their actions, such as successful registrations, login attempts, and error messages for failed actions.  <br>

   *  2.1.4. The application shall maintain consistency in design elements and layout across different pages to enhance user familiarity and usability.  <br>

</details>

<details>
<summary><strong>2.2. Accessibility and Availability</strong></summary>

   *  2.2.1. Users shall be able to access the application from various web browsers, including popular options like Chrome, Firefox, Safari, and Edge. <br>

   *  2.2.2. The application shall be in English.  <br>

   *  2.2.3. The application shall comply with Web Content Accessibility Guidelines.  <br>

   *  2.2.4. The Android application shall support Android 5.0 and upper versions. <br>


</details>

<details>
<summary><strong>2.3. Security</strong></summary>

   *  2.3.1. The passwords stored in the database of the system shall be encrypted using the default encryption provided by Django. <br>
   


</details>

<details>
<summary><strong>2.4. Performance and Reliability</strong></summary>

*  2.4.1. The application shall have response times less than 100 ms for user interactions. <br>

*  2.4.2. The application shall be capable of handling concurrent user requests efficiently. <br>


</details>
<details>
<summary><strong>2.5. Legal </strong></summary>

*  2.5.1. The application shall follow KVCC privacy rules. <br>
*  2.5.2. The application should block all users that engage in illegal activities through the application. <br>


</details>
<details>
<summary><strong>2.6. Annotation Requirements </strong></summary>

*  2.6.1. The system shall comply with W3C Open Annotation Standards. <br>


</details>
