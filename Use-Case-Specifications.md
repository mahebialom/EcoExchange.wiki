# Use Case ID: UC1 - Create New User Account

## Actor
Seller and Buyer

## Description
1. The user navigates to the "Create New Account" page.  
2. The user inputs required information: email or phone, password, confirm password, name, address, etc.  
3. The system validates the information:  
   - Ensures email format is valid.  
   - Checks password meets security requirements.  
   - Confirms that required fields are filled.  
4. If all information is valid, the system stores the new account in the database.

## Exception
1. Required page not found.  
2. No database connection.  
3. Invalid email format.  
4. Password does not meet security requirements.  
5. Mandatory fields missing.

## Precondition
1. The "New User" page is accessible and fully loaded.

## Post Condition
1. Successful: The user account is created successfully, and the user is redirected to the login page or homepage.  
2. Unsuccessful: The user remains on the same page, and the system displays an error message indicating the failure reason (e.g., invalid input or missing fields).

---

# Use Case ID: UC2 - Login

## Actor
Seller and Buyer

## Description
1. Input user email/phone no and password.  
2. Check user id and password (User authentication).  
3. Save email/phone and passwords (Cookies).  
4. The user is logged into the system and redirected to the home page or dashboard.

## Exception
1. Account locked due to too many failed login attempts.  
2. Invalid email/phone or password.

## Precondition
1. The user has registered an account into the system.  
2. The login page URL is accessible.  
3. The user has a valid email/phone and password.

## Postcondition
1. Successful login: Log into the system.  
2. Unsuccessful login: Logging failed.

---

# Use Case ID: UC3 - Manage Profile

## Actor
Seller and Buyer

## Description
1. Edit name, contact details, password.  
2. Save the edited information.  
3. Check the profile information.

## Exception
1. Page not found.  
2. No database connection.  
3. Invalid information.  
4. Access denied format.

## Precondition
1. The user is must logged into the system

## Postcondition
1. Successful update: The profile is edited and updated, with a confirmation message displayed.  
2. Unsuccessful update: The system does not save changes, and an error message prompts the user to correct any issues.

---

# Use Case ID: UC4 - Create Listing

## Actor
Seller

## Description
1. Seller navigates to the create listing page.  
2. Seller enters item details (title, description, category, price, condition) and uploads photos.  
3. System validates the information.  
4. System creates the listing and notifies the seller.

## Exception
1. Page not found.  
2. No database connection.  
3. Image size is too large.  
4. Not fill the * marks Filled.

## Precondition
1. The seller must be logged in.

## Postcondition
1. Successful creation: The item listing is created, active, and visible to buyers in the appropriate category.  
2. Unsuccessful creation: The listing is not created
