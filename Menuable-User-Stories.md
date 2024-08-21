### **Menuable is a lightweight food ordering app that allows customers to place orders based on the menu of the week for weekend delivery.**

# Signup
### **As an unauthorized user, I want to be able to signup to use the app via a modal that allows me to create a username and password to login**
### _Questions_
* How will an unregistered and unauthorized user be able to become an authorized user?
    * An unregistered and unauthorized user will be able to sign up for the website via a sign-up form modal.
* What information will the user provide to sign up?
     * The user will provide an email address, first name, last name, phone number, delivery address and preferred password on a clearly laid-out form.
* What happens if the user provides invalid data?
     * If the user provides invalid data, the form will display error messages for each invalid field and the submit button will be inactive. This allows the user to easily correct the errors and continue the signup process.
# Login
### **As an unauthenticated user, I want to be able to login to the website via a form, so that I can access my account and boards.**
### _Questions_
* Will the user enter a username or an email to login?
    * Users will log in using an email or username and password combination.
* What routes should an unauthorized user use for login?
    * Unauthorized users will use the /login route to access the login page.
* Where should the user be redirected after login?
    * Upon successful login, users will be redirected to the /homepage.
* What happens if the user doesn't exist yet?
    * Display the message Invalid Login please try again or signup if you haven't registered.
* What happens if the User enters the wrong password?
    * If a user enters an incorrect password, the system will indicate that the validation failed and repopulate the form with the previously entered valid entries.
* Should this story include allowing a user to reset their password?
    * Not yet -- maybe in a future story.
### _Acceptance Criteria_
1. If I am a user not signed up
    * I will only have visibility of the homepage
    * I will see a prompt to signup or login and a button with a demo account
2. If I am a user who is signed up
     * I will be able to login from the homepage
# Demo User
### **As a first-time user who just wants to try out Menuable, I want to be able to login as a demo user with a single button click on the login and signup form, so that I can explore the site features without having to signup.**
### _Questions_
* Will the user be able to view menu items?
    * Yes, just as a non-logged in user will be able to view menu items.
* Will the user be able to add/remove items from the cart?
     * Yes, because there will be no actual linked payment system and the user will be alerted that the order is for demonstration purposes only.
* Will the user be able to complete an order?
     * Yes, the user will be able to create and submit an order for demonstration purposes.
* Will the user be able to view order history?
    * Yes, for demonstration purposes, a user will be able to view the previous orders page of the demo account.
* What routes should we use for the Demo user?
    * The Demo user will have access to the “/“ menu page.
    * The Demo user will have access to the "users/demo/orders" previous orders page.
    * The Demo user will have access to a Demo “/users/demo” profile page.
* Will the user be able to receive actual orders?
   * No, the Demo user will not be able to receive orders nor enter any payment information as the site is for demonstration purposes only.
# Menu
## Create a Cart
### **As an authorized user, I want to be able to create a cart so that I can add items to place an order.**
### _Questions_
* Will a user be able to create a cart?
     * Yes, any authorized user can create a cart by adding the first item.
* Will a user be able to view their current cart?
    * Yes, a user, when logged in, will be able to view the current contents of the cart.
### _Acceptance Criteria_
1. If I am a user that is signed-in
    * When I am at the "menu" route
    * I should see either:
         * A header followed by all the available items on the current menu.
         * Each item will have a card with information about the item and a button to add the item to the cart.
2. When I click "Create Your First Board"
    * I will be shown a form to create a board
    * When I create and save the board it will be visible in my profile page
    * When I click on the board it will open and display on the page
3. When I refresh the page
     * Then I should still be logged in
## Update/Delete Board
**As a board owner, I want to be able to edit and delete a board I created.**
### _Questions_
* Will a board owner be able to edit a board they created?
    * Yes a board owner can edit a board they created.
* Will a board owner be able to delete a board they created?
     * Yes a board owner can delete a board they created.
### _Acceptance Criteria_
1. Given that I am a logged-in user and the board owner/creator
    * When I update a board I will be shown a form to make changes and save
    * When I save it, my changes will be visible
    * When I delete a board
    * I will be prompted a second time before deletion
    * After I click confirm
    * The board and all of its content will be deleted
## Add members to board
### **As an authorized user and creator of a board, I want to be able to add team members so that they can access the board.**
### _Questions_
* Will a user be able to add team members that are signed up to their board as collaborators?
    * Yes, a board owner will be able to add team members to their board using the username of signed up users.
* Will a board owner be able to add team members that haven't signed up yet to their board as collaborators?
    * No, a board owner will not be able to add team members unless they have signed up for an account first.
### _Acceptance Criteria_
1. As a logged-in user and board owner/creator
    * When I add a member to my board by registered username
    * The user will be listed as a member and they will have access to the board and its content
### **As an authorized user and member of a board, I want to be able to access and view the board so that I can be in the loop on task assignments and progress.**
### _Questions_
* Will an authorized user be able to access and view a board and its content when logged in?
    * Yes, an authorized user who is given access by the board owner will be able to access and view a board and its content when logged in.
* Will an authorized user be able to edit or delete a board?
    * No, only the board creator can edit or delete a board.
### _Acceptance Criteria_
1. If I am a user who is not signed up
    * I will not be able to view any boards nor their content
2. If I am a user that is not a member of a board or the creator of a board
    * I will not be able to view the board nor its content
3. If I am a logged-in user
    * I will be able to view any board that I created or that I am a member of in addition to its content
# Review
## Create a List
### **As an authorized user and creator or member of a board, I want to be able to create custom lists on my board so that I can monitor and control work flow.**
### _Questions_
* Will a board creator be able to create lists to be named and arranged as they want?
    * Yes, a board creator will be able to create lists within a board they created as well as name and organize them as they want.
* Will a board member be able to create lists to be named and arranged as they want?
    * Yes, a member will be able to create lists on boards where they are a member.
### _Acceptance Criteria_
1. If I am not a registered user or not logged in
    * I will not be able to create new lists
2. If I am logged in and the board owner/creator or member
    * I will be able to create new lists on the board