# USER
- # Sign Up
    * As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.
- # Log In
    * As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    * When I'm on the `/login` page:
        * I would like to be able to enter my email and password on a laid out form.
        * I would like the website to log me in upon successful completion of the lob-up form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the log-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.
- # Demo User
    * As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
        * When I'm on either the `/signup` or `/login` pages:
            * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.
- # Log Out
    * As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    * While on any page of the site:
        * I can log out of my account and be redirected to a page displaying recent FauxTweets.
        * So that I can easily log out to keep my information secure.

# TASK
- # Create task
    * As a logged-in user, I want to be able to create new tasks
    * I would like to create a task by clicking a button on the homepage '/'
    * I would like to set info of my task through a modal form
- # Complete task
    * When on the homepage '/'
    * I would like to check off tasks
- # edit task
    * When on the homepage '/'
    * I like to click the edit button of a task to edit deadlines, tags, checklists, and notes, of the task.
- # delete task
    * When on the homepage '/'
    * I like to click the delete button to delete a task

# GROUPS
- # Create Groups
    * As a logged-in user. I want to be able to create groups
        * When on '/groups/:groupId'
            * I want to create a group by clicking the create group button
- # Edit Groups
    * As an organizer of the group. I want to be able to edit the group
        * When on '/groups/:groupId'
            * I want to edit the group name, members, and tasks of the group.
- # delete Groups
    * As an organizer of the group. I want to be able to delete the group
        * When on '/groups/:groupId'
            * I want to  delete the group by clicking the delete button
- # viewing Groups
    * As a logged-in user
        * When I'm on '/groups' page
            * I want to see all the groups that I am a member or the organizer of

# REWARDS
- # Gifting Rewards
    * As a logged-in user. I want to be able to gift rewards
        * When on the rewards page '/rewards'
            * I want to gift reward points to my peers by clicking the create button and choosing from a list of my peers that I can gift the reward to
- # Viewing Rewards
    * As a logged-in user. I want to be able to view all my rewards
        * When on the rewards page'/rewards'
            * I want to see the total reward points that I have and history of peers who have gifted me reward points.

# TASK ITEM CHECKLISTs
- # Creating task checklist
    * As a logged-in user. I want to be able to create checklists for my tasks
        * when creating or editing a task in the '/'
            * I want to be able to add multiple checklists to my task
- # deleting task checklist
    * As a logged-in user. I want to be able to view my checklist and check as I complete them
