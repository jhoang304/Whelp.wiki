# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar. 
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Business

### Creating Business

* As a logged-in user, I want to be able to create a business, such as restaurants, to the whelp homepage.
  * While on the `/business` page:
    * I can create a new business, which will include photos, hours, and other information.
      * So I can share my new business with others.

### Viewing Business

* As a logged-in or logged-out user, I want to be able to view an individual business with its relevant information.
  * While on the `/business/:id` page: 
    * I can view the specific business along with its associated information such as photos, hours, average rating, reviews, etc. 
      * So that I can determine whether what restaurant will be a good option during that time.

### Updating Business

* As a logged-in user, I want to be able to update a business I have already created by clicking an Edit button associated with the business.
  * While on the `/business/:id` page:
    * I can click the "Edit" button to make changes for a business that I own.
      * So that I can fix any errors in the information that have already been posted in my business.

### Deleting Business 

* As a logged-in user, I want to be able to delete a business I created by clicking a Delete button associated with the business.
  * While on the `/business/:id` page: 
    * I can click the "Delete" button to permanently delete a business I own. 
      * So that when my business gets closed down permanently, I can easily remove it. 

## Review 

### Creating Review 

* As a logged-in user, I want to be able to create a new review for businesses that I have visited. 
  * While on the `/business/:id/review` page: 
    * I can create a new review which will include a description and a star rating. 
      * So that I can share my experience with other users.

### Viewing Review

* As a logged-in or logged-out user, I want to be able to view a business with its corresponding reviews. 
  * While on the `/business/:id` page:
    * I can view the business information along with its reviews. 
      * So that I can gain a better perspective on how well the business operates and treats its customers.

### Updating Review 

* As a logged-in user, I want to be able to edit a review I created by clicking an edit button associated with the review. 
  * While on the `/business/review/:reviewid` page: 
    * I can click the "Edit" button to make changes on a review that I have already posted. 
      * So that I can fix any errors in my description or add more details. 

### Deleting Review

* As a logged-in user, I want to be able to delete a review I created by clicking a Delete button associated with the review. 
  * While on the `/business/review/:reviewid` page:
    * I can click the "Delete" button to permanently delete the review I posted. 
      * So that if I decide I don't want to share my experience with that business, I can easily remove it. 


