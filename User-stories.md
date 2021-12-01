1. Product Listings
  - [READ] Show list of products
  - [Create] Users log in to create item listing for sale
  - [Update] Users log in to edit their item listing
  - [Delete] Users log in to delete items 



### Splash page / Home page

1. All users should see things below in order to use the website:
   - Festive item cards that link to product pages
   - Nav bar with sign-in/-up/-out functionality
   - Search 
   - Category links (Bonus)


### Authentication
#### Sign-Up
 - As a logged out user, I want to see the sign-up button prominently displayed on the top of the page
   - [ ] Have a button in the top-right nav bar
 - When I click on the button, I want a form displayed that will allow me to create an account with the website, so I can use it.
   - [ ] Renders sign-up form
   - [ ] The form has:
      - [ ] `email` and `password` and `confirmPassword` fields
      - [ ] `submit` button
      - [ ] Use `post` method with action of `/signup`
   - [ ] Once user is signed-up, redirect them to the homepage with signed-in credential

#### Log-in
  - As any type of user, I want to see the log-in / sign-up button prominently displayed on the top of the page
   - [ ] Have a button in the top-right nav bar
  - When I click on the sign-in button, I want to be able to log in, so I can use the website
    - [ ] Renders log-in form
    - [ ] The form has:
       - [ ] `email` and `password` fields
       - [ ] `submit` button
       - [ ] Use `post` method with action of `/login`
    - [ ] Once signed in, redirected to home page as logged-in user
    - [ ] Clear error validation with pre-filled `email` field


#### Log-Out
 - As a logged-in user, I want to see the `log-out` button prominently displayed on the top of the page
   - [ ] Log-out button replaces the two log-in and sign-up buttons in the nav bar
   - [ ] When you click on it
      - [ ] it should terminate your sessions
      - [ ] it should provide a clear message that you have been signed-out
      - [ ] redirect to the home page

### Product Listing

1. -in users