# Users

## Sign Up
 - As an unregistered and unauthorized user, I want to be able to sign up via a sign-up form:
    - When I'm on the `/signup` page:
        - I would like to be able to enter my email, first name, last name, username, date of birth, and preferred password on a clear laid out form.
        - I would like to be logged in upon a successful completion of the sign-up form.
    - When I enter invalid data onto the sign-up form:
        - I would like to be informed of the validations I have failed to pass, and repopulate the form with my valid entries (except for my password).
        - This way I can refill the invalid fields while also not having to refill the valid fields.

## Log in
- As a register and unauthorized user, I want to be able to log in via a log-in form page:
    - When on the `/login` page:
        - I would like to able to enter my email/username and password on a clear laid out form.
        - I would like to be logged in upon successful completion of the log-in form.
    - When I enter invalid data onto the log-in form:
        - I would like to be inform me of the validations I have failed to pass, and repopulate the form with my valid entries.
        - This way I can refill the invalid fields while also not having to refill the valid fields.

## Demo User
- As an unregister and unauthorized user, I would like an easy to find and clear button on the `/login` page to allow me to visit and access the site as a guest without signing up or logging in.
    - When I'm on the `/login` page:
        - I can click on a Demo User button to log me in and allow me access as a normal user.
            - So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log out
- As a logged in user, I want to log out via an easy to find log out button located at the bottom of the sidebar inside a dropdown that appears when clicking on the user's profile information.
    - While on any page:
        - I can log out of my account and be redirected to the landing page.
            -  So that I can easily log out to keep my information secure.

# Tweets

## Create Tweets
* As a logged-in user, I want to be able to create new tweets:
  * Logged-in users can create new tweets by typing into the 'What's happening?' text-box located at the top of the feed of tweets when on the `/home/:userId`:
    * Submit the tweet by clicking the 'Tweet' button at the bottom-right corner of the text-box.
    * Clicking the 'Tweet' button won't work if the logged-in user doesn't fill out the tweet's content.
  * Logged-in users can also create tweets by clicking the 'Tweet' button located near the bottom of the sidebar:
    * Upon clicking the 'Tweet' button, a modal will appear and users can create a tweet.
    * Clicking the 'Tweet' button on the modal's form won't work if the logged-in user doesn't fill out the tweet's content.

## View Tweets
* As a logged-in user, I want to view the tweets that users I follow have created:
  * Logged-in users can see the tweets of their follows on the main feed which is located in the center of the homepage.
  * Logged-in users can see individual tweets by clicking on a tweet:
    * Logged-in users will be redirected to that tweet's individual page and can view that tweet and its replies which is on `/:loggedInUsersId/tweets/:tweetId`.

## Edit or Delete Tweets
* As a logged-in user, I want to be able to edit or delete tweets:
  * Only the user that created the tweet can edit or delete that tweet.
  * When a user clicks on the "..." dropdown, the edit and delete options will appear:
    * Upon clicking the edit option a modal will appear and the user can change the content of their tweet and submit the change.
    * Upon clicking the delete option a modal will appear and the user will be asked to confirm the deletion and upon confirmation the tweet will be deleted.

# Replies

## Create Replies
* As a logged-in user, I want to be able to create replies to tweets.
  * Logged-in users can reply to tweets by clicking the thought-bubble icon located under the contents of a tweet:
    * Upon clicking the icon, a modal will appear showing the tweet and a text-box for your reply.
    * Click the 'Reply' button to submit the reply
    * Clicking the 'Reply' button won't work if the logged-in user doesn't fill out the reply's content.

## View Replies
* As a logged-in user, I want to be able to view the replies of tweets.
  * Logged-in users can view all the replies of a tweet:
    * Replies can be viewed on the tweet's individual page by clicking on a specific tweet.
    * The replies to a tweet are located directly under the tweet's content.

## Edit or Delete Replies
* As a logged-in user, I want to be able to edit or delete replies:
  * Only the user that created the reply can edit or delete that reply.
  * When a user clicks on the "..." dropdown located in the top-left corner of the reply, the edit and delete options will appear.
    * Upon clicking the edit option a modal will appear and the user can change the content of their reply and submit the change.
    * Upon clicking the delete option a modal will appear and the user will be asked to confirm the deletion, and upon confirmation the reply will be deleted.

# Follows

## Follow other users
* As a logged-in user, I want to be able to follow other users that I choose.
  * Logged-in users can follow other users by clicking the 'Follow' button located on that users profile page which is on `/users/:userId`:
    * Upon clicking the button, the button will change from 'Follow' to 'Following' to indicate that you have successfully followed that user.

## Unfollow other users
* As a logged-in user, I want to be able to unfollow users that I no longer want to follow.
  * Logged-in users can unfollow other users by clicking the 'Following' button located on that users profile page which is on `/users/:userId`:
    * When hovering over the button, the button will change from 'Following' to 'Unfollow'.
    * Upon clicking the button, a modal will appear to confirm the completion of unfollowing that user.
    * Upon submitting the unfollow, the 'Following' button will change to 'Follow' to indicate that you have successfully unfollowed that user.

## View Users Followers and Follows
* As a logged-in user, I want to be able to view the other users that I follow or that follow me:
  * On the a users profile page, the number of people that follow them and that they follow will be displayed under the users profile information:
    * When a user clicks the 'Followers' display, the user will be redirected to that profiles `/users/:userId/followers` page where they can view all the other users that follow that individual user.
    * When a user clicks the 'Following' display, the user will be redirected to that profiles `/users/:userId/following` page where they can view all the other users that the individual user follows.

# Likes

## Like Tweets
* As a logged-in user, I want to be able to like tweets that I choose.
  * Logged-in users can like tweets by clicking the heart-icon located at the bottom-right of a tweets content:
    * Upon clicking the icon, the icon will change from transparent to the color red to indicate that you have successfully liked that tweet.

## Unlike tweets
* As a logged-in user, I want to be able to unlike tweets that I have liked.
  * Logged-in users can unlike tweets by clicking red heart-icon:
    * Upon clicking the icon, the icon will change from the color red to a transparent icon to indicate that you have successfully unliked that tweet.

## View Likes
* As a logged-in user, I want to be able to view the amount of likes and the users who have liked a tweet:
  * On the tweets individual page you can see the number of likes a tweet has and can click on that display:
    * When a user clicks display, a modal will appear populated with all the users that have liked that tweet:
      * Next to each user, the option to follow or unfollow those users will be available.
      * A user can also click on that users display and be redirected to that users individual profile page.
