## Backend Route

## SCHEMA

#SCHEMA
![Screenshot 2023-03-20 at 4 31 15 PM](https://user-images.githubusercontent.com/63083824/226459023-d1eb6c44-a2f7-4dce-be72-a0b69ea04fe6.png)


#BACKEND ROUTES
##Pet Profiles
GET /api/users/pet-profile

##Create pet profile
POST /api/users/new-pet

# Edit pet profile
PUT /api/users/:petId

# Delete pet profile
 DLETE /api/users/:petId


# View Toys
all toys
GET /api/products

# Toy detail page
GET /api/products/:productId

# Reviews
Get reviews of toy
GET api/products/:productId/reviews

add toy review
POST api/products/:productId/reviews

delete Review
DELETE api/products/:productsId/:reviewId

# Shopping Cart

Create a new shopping cart
POST api/cart

Add items to shopping cart
POST /api/cart/:cartId

edit cart items 
PUT /api/cart/:cartId

# Search
search the database for a product
GET /api/search/:search

# BONUS FEATURE
# Orders

See all place orders
GET /api/orders/

#update an Order
PUT /api/orders/:orderId

Cancel an order
DELETE /api/orders/:orderId

