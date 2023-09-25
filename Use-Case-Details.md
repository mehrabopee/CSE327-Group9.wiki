# Title: Registration
**Actor:** User and Admin

**Scenario:**

1. A person needs to register an account giving their personal information, username and password.
2. They need to confirm their password. 

**Pre-condition:**

1. User needs to know English.
2. User must have suitable internet connection.
3. User must have a device with a suitable internet connection.

**Post-condition:**

1. Successful: If valid, then the account created is successful.
2. Unsuccessful: If not valid, there would be an error message and the user needs to try again.
3. Exception: Redirect the user to the registration page if unsuccessful.

# Title: Login
**Actor:** User and Admin

**Scenario:**

1. User needs to login with their username and password.

**Pre-condition:**

1. User needs to login with their valid username and password.
2. User must have suitable internet connection.
3. User must have a device with a suitable internet connection.

**Post-condition:**

1. Successful: If valid, then the login is successful.
2. Unsuccessful: If not valid, there would be an error message and the user needs to try again.
3. Exception: Redirect the user to the login page if unsuccessful.

# Title: Create product
**Actor:** Admin

**Scenario:**

1. Admin needs to add the description and price of the product they want to sell.

**Pre-condition:**

1. User must have suitable internet connection.
2. User must have a device with a suitable internet connection.

**Post-condition:**

1. Some required information might be missing. In this case, the admin needs to fill-up the missing information. 
2. Exception: The admin is redirected to the same page.

# Title: Create Category
**Actor:** Admin

**Scenario:**

1. Create a category of products and select the products according to the designated category.

**Pre-condition:**

1. The product must be of the designated category.
2. User must have suitable internet connection.
3. User must have a device with a suitable internet connection.

**Post-condition:**

1. The product does not match the category.
2. Exception: The admin is redirected to the same page.

# Title: Search Products

**Actor:** User and Admin

**Scenario:**

1. User or admin can search products by typing name directly from the search bar of the home page or the category.
2. They can also search for the products by filter by price or filter by category option.


**Pre-condition:**

1. The product must be present. Also the category and the price given must be there.
2. User must have suitable internet connection.
3. User must have a device with a suitable internet connection.

**Post-condition:**

1. The product appears after a successful search.
2. If there is no product, an error message would appear.
3. Exception: The user or admin is redirected to the home page.

# Title: Checkout

**Actor:** User

**Scenario:**

1. User needs to add a product to the cart.
2. User then needs to add their transaction details for payment and their delivery address for shipment.

**Pre-condition:**

1. Transaction details would have to be valid.
2. User must have suitable internet connection.
3. User must have a device with a suitable internet connection.

**Post-condition:**

1. If the method of payment and transaction details are valid, then the payment would be processed and the product would be ready for shipment.
2. If not valid, an error message would be shown.
3. Exception: User would be redirected to checkout page.
