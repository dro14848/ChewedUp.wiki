#Welcome to the ChewedUp wiki!

#User Stories

##Sign Up
As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
When I'm on the /signup page:
I would like to be able to enter my email and preferred password on a clearly laid out form.
I would like the website to log me in upon successful completion of the sign-up form.
So that I can seamlessly access the site's functionality
When I enter invalid data on the sign-up form:
I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
So that I can try again without needing to refill forms I entered valid data into.

##Log in
As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
When I'm on the /login page:
I would like to be able to enter my email and password on a clearly laid out form.
I would like the website to log me in upon successful completion of the lob-up form.
So that I can seamlessly access the site's functionality
When I enter invalid data on the log-up form:
I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
So that I can try again without needing to refill forms I entered valid data into.

##Demo User
As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
When I'm on either the /signup or /login pages:
I can click on a Demo User button to log me in and allow me access as a normal user.
So that I can test the site's features and functionality without needing to stop and enter credentials.


##Log Out
As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
While on any page of the site:
I can log out of my account and be redirected to a page displaying recent FauxTweets.
So that I can easily log out to keep my information secure.

#Chewed Up

## Create a pet profile
as a logged in user, I want to create a profile for my pet
I want to be able to put what type of dog I have, and what breed is it
I also want to be able to create multiple pet profiles for each of my dogs
I would like to edit the information about my pet, 
I would like to delete my pet profile as well


## View toys
As a user, I would like to browse Chewed UP to look for any new toys for my dog, if I see a toy that my pet might like, i would like to see more details about the toy


##Reviews
As a logged in user, I would like to see other users reviews of the product. I would like to add my own review to the product, and delete it as well. 

##Shopping cart
I would like to add as many items as I can afford to my shopping cart.
If I decide to remove or update a quantity of items in my shopping cart, I would like to be able to do that.
Once I am satisfied with my shopping Cart I would like to checkout my Shopping Carts

##Orders
I would like to see my past orders that have been made.
I would like to update an order if its possible, maybe remove an item or update the shipping process

# Search
TBA

#SCHEMA
![Screenshot 2023-03-20 at 4 31 15 PM](https://user-images.githubusercontent.com/63083824/226459023-d1eb6c44-a2f7-4dce-be72-a0b69ea04fe6.png)

#BACKEND ROUTES
##Pet Profiles
GET /api/users/pet-profile

##Create pet profile
POST /api/users/new-pet

##Edit pet profile
PUT /api/users/:petId

##Delete pet profile
 DLETE /api/users/:petId


## View Toys
#all toys
GET /api/products

#Toy detail page
GET /api/products/:productId

##Reviews
#Get reviews of toy
GET api/products/:productId/reviews

#add toy review
POST api/products/:productId/reviews

#delete Review
DELETE api/products/:productsId/:reviewId

##Shopping Cart
# Create a new shopping cart
POST api/cart

#Add items to shopping cart
POST /api/cart/:cartId

#Edit cart items 
PUT /api/cart/:cartId

#Orders
See all place orders
GET /api/orders/

#update an Order
PUT /api/orders/:orderId

Cancel an order
DELETE /api/orders/:orderId

#SCHEMA
![Screenshot 2023-03-20 at 4 31 15 PM](https://user-images.githubusercontent.com/63083824/226459023-d1eb6c44-a2f7-4dce-be72-a0b69ea04fe6.png)