Login
-----

As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

### [](https://github.com/dpxrk/sodium/wiki/User-Stories#questions)Questions

-   Will the user enter a username or an email address to login?
    -   User will login via username and password
-   What routes should we use for login?
    -   User will login via `/login` route
-   Where should the user be redirected after login?
    -   User will be redirected to the `/` homepage
-   Will we allow OAuth authentication via a third party?
    -   Not yet -- maybe in a future story
-   What happens if the user doesn't exist yet?
    -   Display the message `User does not exist. Please register.`
-   What happens if the user enters the wrong password?
    -   Display the message `Invalid Login :( please try again.`
-   Should this story include allowing a user to reset their password?
    -   Not yet -- maybe in a future story
-   Should logging in use session-based or use token-based authentication?
    -   We will use token-based auth for now

### [](https://github.com/dpxrk/sodium/wiki/User-Stories#acceptance-criteria)Acceptance Criteria

1.  Given that I'm a logged-out user and
    -   When I'm on the `/login` route
    -   Then there will be a login form with a username and password field and a "Login" button to submit the form.
2.  When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
    -   Then at the top of the form, I will see a red message `Invalid Login :( please try again.`
3.  When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
    -   Then at the top of the form, I will see a red message `Invalid Login :( please try again.`
4.  When I try to fill out the form with a valid email and password and press press Enter or press the "Login" button
    -   Then I will be redirected to the homepage at the `/` route.
5.  Given that I am a logged-in user
    -   When I refresh the homepage at the `/` route
    -   Then I will still be logged in
6.  Given that I am a logged-out user
    -   When I try to navigate to the homepage at the `/` route
    -   Then I will be redirected to the `/login` route

[](https://github.com/dpxrk/sodium/wiki/User-Stories#signup)Signup
----------------------------------------------------------------------------------------------------------

As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access Sodium.

### [](https://github.com/dpxrk/sodium/wiki/User-Stories#questions-1)Questions

-   Will the user enter a username and an email address to signup?
-   Will we confirm their password during signup?
-   What routes should we use for signup?
-   Where should the user be redirected after signup?
-   Will we allow OAuth authentication via a third party?
-   What happens if the user with the username or email already exists?
-   What happens if the user enters the wrong password confirmation?

### [](https://github.com/dpxrk/sodium/wiki/User-Stories#acceptance-criteria-1)Acceptance Criteria

1.  Given that I'm a user who has not signed up yet and
    -   When I'm on the `/signup` route
    -   Then there will be a signup form with an first name, last name, email, username, and password field and a "Sign Up" button to submit the form.
2.  When I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
    -   Then at the top of the form, I will see a red message `User with that email or username already exists.`
3.  When I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Sign Up" button
    -   Then at the top of the form, I will see a red message `Password must be at least 6 characters long.`
4.  When I try to fill out the form with a password without a number and press Enter or press the "Sign Up" button
    -   Then at the top of the form, I will see a red message `Password is missing at least 1 number.`
5.  When I try to fill out the form with a password without a special character (i.e !@#$) and press Enter or press the "Sign Up" button
    -   Then at the top of the form, I will see a red message `Password is missing at least 1 special character(i.e !@#$)`
6.  When I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
    -   Then I will be redirected to the homepage at the ```/``` route.
7.  Given that I am a user that just signed up
    -   When I refresh the homepage at the ```/``` route
    -   Then I will still be logged in

[](https://github.com/dpxrk/sodium/wiki/User-Stories#demo-user)Demo User
----------------------------------------------------------------------------------------------------------------

As a Demo User, I want to learn how to interact with a website interface that I have never seen before, so that I can read and write articles, and subscribe to authors I want to follow.

-   How do I access the site as a demo user?
-   Can a logged in user find/use the demo?
-   Am I being tracked in any way?
-   What restrictions are there on the demo user profile?


1.  Given that I'm a logged out or unregistered user that would like to use the site via a demo profile
    -   When I click on the 'Get Started' button in the upper right-hand navbar, a modal will popup with the ability to register as a new user 
    or continue as a demo user
    -   Then after selecting the 'Continue as Demo User' option, I will arrive at the home page with the trending articles displayed
2.  Given that I am on the site as a registered and logged in user
    -   Then I will not be able to access the demo user option
3.  Given that I am on the site as a demo user
    -   Then I will be tracked only in the sense that my session id is registered under the demo user profile in order to access demo user 
    content/functionalities
    -   When I close my browser, I will be signed out of my session and therefore required to either register, log in or continue as a demo 
    user
4.  Given that I am on the site as a demo user
    -   Then I will not be able to comment, 'salt' or publish any articles
    -   When I am accessing the site as a demo user I will also not be able to edit any profile features


[](https://github.com/dpxrk/sodium/wiki/User-Stories#logout)Logout
----------------------------------------------------------------------------------------------------------

As a logged-in user, I want to logout via a button on the navigation bar, so that I can hide my account information to the rest of the users on this device.

-   Where will a logged-in user be able to logout?
-   What is required to logout?


1.  Given that I'm a logged-in user that would like to logout
    -   When I am on any page within the site, I will have access to the logout option via the dropdown menu that is activated upon clicking on my avatar

2.  Given that I am a logged-in user that is selecting the logout option in the dropdown menu
    -   When I select 'logout', I will be logged out of my account and redirected to the home page ```/```

[](https://github.com/dpxrk/sodium/wiki/User-Stories#see-all-the-salt)See all the Salt
----------------------------------------------------------------------------------------------------------------------------------

As a logged-in user, I want to see trending salty stories that users have created on Sodium, so that I can see what is making people feel salty.


-   Where will trending stories be located on Sodium?
-   What constitutes a trending story?
-   What happens if a user selects a story?
1.  Given that I'm a logged-in user that would like see trending stories
    -   When I navigate to the 'home' page ```/```, all trending stories will be displayed
2.  Given that I am a logged-in user viewing trending stories
    -   Then I will see the top X stories with the most 'salts'
3.  Given that I am a logged-in user that selects a trending story
    -   When selected, I will be redirected to the route ```/articleTitle-articleId```


[](https://github.com/dpxrk/sodium/wiki/User-Stories#publish-an-article) Publish an Article
--------------------------------------------------------------------------------------------------------------------------

As a logged-in user, I want to be able to publish an article via a form at the top of the homepage, so that I can share with others my salty thoughts.


-   Where will a logged-in user be able to compose and post an article?
-   What restrictions are there on posting an article?
-   What routes should we use for the article creation process?



1.  Given that I'm a logged-in user that would like to post an article
    -   When I click on my avatar in the upper right-hand navbar, a drop down menu will contain the option 'Write a story'
    -   Then after selecting this option, I will arrive at a new page with the ability to create a 'Title' and 'Tell your story...'

2.  Given that I am a logged-in user that is writing a story
    -   Then I will not be able to publish an empty (unwritten) story

3.  Given that I am a logged-in user that selects the 'Write a story' option from the navbar dropdown menu
    -   When selected, I will be able to post a story via the '/new-story' route
    -   Then I will be redirected to the `/p/:id/edit` route, after selecting the 'Publish' button, to preview my story 
    -   When I have finalized my story and am ready to finalize my publication,  I will select the 'Publish Now' button 
    -   Then I will be redirected to ```@userName/articleTile-articleId``` to view the story


[](https://github.com/dpxrk/sodium/wiki/User-Stories#Salt-an-article) Salt an Article
----------------------------------------------------------------------------------------------------------------------

As a logged-in user, I want to be able to throw salt at articles, so that other users know that I feel salty too.

[](https://github.com/dpxrk/sodium/wiki/User-Stories#Salt-an-article-5) Questions

-   How will the we see the amount of salt on an article?
-   How will the user be able to salt the article?
-   What will happen if the user salts the article by accident?
[](https://github.com/dpxrk/sodium/wiki/User-Stories#acceptance-criteria-5)Acceptance Criteria
1.   Given that I'm a user who is signed in
     - I can see the saltiness of any article at the top of the page
2.   When I want to salt an article
     - I will need to go to the comment section of the article and
     - find the salt icon in order to salt the article.
3.   When I salt an article by accident
     - I can re-click the salt icon to take my salt back

[](https://github.com/dpxrk/sodium/wiki/User-Stories#user-profile-page)User Profile Page
--------------------------------------------------------------------------------------------------------------------------------

As a logged-in user, I want to be able to see all the articles that I created, so that I can browse through all my salty thoughts that I shared with the other users on Sodium.

As a logged-in user, I want to be able to see all the articles for a single user other than myself, so that I can browse through all the thoughts for the user that I'm interested in knowing more about at the moment.

Questions:
-   How can a user see all their created articles?
-   How will the tab for a user seeing created articles be made?
-   What route will the button that takes a user to their articles follow?
-   How can a user see other Salt Miners’ articles?
-   What route will a button press on the “Miners’ Articles” button follow?
-   How can I see just a specific Salt Miners’ Articles?
-   Where would this search bar be created?
-   How would the search bar find different search terms?

Acceptance Criteria
1. Given that I’m registered user and publisher on Sodium
   - When I’m on the main “Feed and Follow” page, I will look for a button in the form of a tab named >insert Possible Names here< in the top right corner that will take me to my articles.
2. When I, as a registered user and publisher, click this tab button 
   - It will be formatted in the index.pug file.
   - Then it is formatted on the front end and sent back so I can see the articles.
3. When I, as a user and publisher, click the tab to show me my articles
   - It will follow the ```username/users/articles``` route.
4. As registered user on Sodium that prefers to only read other’s articles and rate them
   - When I’m on the main “Feed and Follow” page, there will be a button/tab named >insert Possible Names here< in the top left corner that will take me to all available articles.
5. When I, as registered user presses the tab that takes me to all other articles
   - It will be created and formatted on the index.pug file and 
   - It will follow the ```users/articles``` route.
6. As a logged in and registered user wanting to find a specific article
   - I can use the search bar which will be located at the top of the page right in the center 
   - And this search bar can be used to search for a specific UserName, LastName, FirstName, ArticleName or ArticleType.
7. As a logged in and registered user when I use the search bar
   - I know it would exist in a cross between the app.js for the request and response function,
   - and on the HTML and CSS pages for proper formatting (I’m not sure this would use a pug file).
8. When I type in a specific search term to find an article
   - When I press “enter” I know the code will parse through the different tables in the databases 
   - And then it will bring back the requested information.

		


