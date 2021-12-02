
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
- All users can view the products
 - selected products on the homepage (10-20 items) 
 - all items belonging a CATEGORY on separate page, as a list or table
- Logged-in users can add a product so they can sell it
 - Button on the navbar that says "SELL ITEM"
   - Clicking on the link takes you to the page that has the SELL ITEM form
   - The form contains all the fields for required information
     - Name
     - Price
     - Image
     - Description
     - Category
- Logged-in users can delete listed items
  - On the product page, there should be a delete button?
- Logged-in users can update listed items
  - On the product page, there should be an edit button that takes you back to the pre-filled add form

