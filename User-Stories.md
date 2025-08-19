# # User Stories for E-commerce Platform

## I. User Registration and Account Creation

### User Story:
As a user, I want to register and create an account so that I can start buying and selling items.

### Acceptance Criteria:
- User provides their **email** and **password**.
- If email and password are provided, the system sends a **verification email** to confirm the account.
- Once email verification is confirmed, the user is successfully registered.
- After registration, the user can log in using their email and password.
- Upon successful login, the user can update their **profile information** (e.g., name, address, phone number).
- If login is unsuccessful, the system prompts:  
  > “Login failed. Please check your credentials and try again.”
- If the user forgets their password, they can request a **reset link** via email.
- After resetting the password, the user is notified with:  
  > “Password reset successful. You may now log in.”

---

## II. Secure Login and Logout

### User Story:
As a user, I want to log in and log out securely so that my account remains safe.

### Acceptance Criteria:
- If login credentials are correct, the system logs the user in and redirects them to their dashboard or homepage.
- If login credentials are incorrect, the system displays:  
  > “Login failed. Please check your credentials and try again.”
- After a successful login, the system maintains the user session securely until they choose to log out or the session times out.
- User clicks the **"Logout"** button to log out securely from the platform.
- Upon successful logout, the system displays:  
  > “You have successfully logged out.”
- If a session times out due to inactivity, the system automatically logs the user out and prompts:  
  > “Session expired. Please log in again.”

---

## III. Seller Listing an Item

### User Story:
As a seller, I want to list an item with photos and details so that I can attract buyers.

### Acceptance Criteria:
- Seller clicks on **"List an Item"** to start adding their product.
- Seller uploads multiple **photos** of the item (with a set maximum number and file size).
- Seller enters item details including **title**, **description**, **price**, **category**, and **condition**.
- The system ensures that all required fields are completed before allowing the listing to be submitted.
- Seller clicks **"Submit"** to post the listing.

---

## IV. Buyer Search for Items

### User Story:
As a buyer, I want to search for items using keywords so that I can find what I need.

### Acceptance Criteria:
- Buyer enters **keywords** (e.g., product name, category, or brand) into the search bar.
- The system processes the search and displays relevant items that match the entered keywords.
- The buyer can refine the search using **filters** (e.g., price range, location, item condition, and category).
- The system updates the search results based on the selected filters.
- If no items match the keywords, the system displays:  
  > “No results found. Try different keywords.”
- Buyer can sort the results by criteria such as **relevance**, **price**, or **newest listings**.

---

## V. Buyer Filters for Search Results

### User Story:
As a buyer, I want to filter search results by category, price, and condition so that I can narrow down my options.

### Acceptance Criteria:
- Buyer performs a keyword search or views all items.
- The system presents **filter options** for **category**, **price range**, and **item condition** (new, used, etc.).
- Buyer selects a **price range** slider or inputs a **minimum and maximum price** to filter items within a specific budget.
- Buyer chooses the **item condition** (e.g., new, like new, used) to view items that meet their preferences.
- The system updates and narrows the search results based on the selected filters.
- If no items match the applied filters, the system displays:  
  > “No results found for the selected filters.”
- Buyer can reset or adjust the filters to widen or further refine the search results.

---

## VI. Item Details for Buyers

### User Story:
As a buyer, I want to view detailed information about an item so that I can make an informed purchase decision.

### Acceptance Criteria:
- Buyer clicks on an item from the search results or listing page.
- The system displays a **detailed item page** with information.
- Buyer can view additional information like **seller ratings**, **reviews**, and **item availability**.
- If satisfied with the details, buyer can proceed to contact the seller or add the item to their cart for purchase.
- If the buyer needs more information, they can **message the seller** directly through the platform.

---

## VII. Messaging System for Communication

### User Story:
As a user, I want to send and receive messages about items so that I can communicate with other users.

### Acceptance Criteria:
- User clicks on the **"Contact Seller"** or **"Message"** button from an item’s details page.
- The system opens a **messaging interface**, allowing the user to type and send a message to the seller.
- The seller receives the message in their inbox within the platform and is notified of new messages.
- Seller can respond to the buyer’s message, and both parties can engage in conversation.
- The system ensures that messages are delivered and shows a notification when a new message is received.
- Users can view their message history under **"Messages"** or **"Inbox"**.
- If the message delivery fails, the system displays:  
  > “Message not sent. Please try again.”
- The system allows users to **block** or **report** other users if necessary.

---

## VIII. Seller Rating and Review by Buyers

### User Story:
As a buyer, I want to rate and review sellers so that I can help other buyers make decisions.

### Acceptance Criteria:
- After completing a purchase, the buyer is prompted to **rate the seller** on a scale (e.g., 1 to 5 stars).
- The buyer can write a **review** detailing their experience.
- The system allows the buyer to submit the rating and review, which will be displayed publicly on the seller’s profile.
- Once the review is submitted, the system displays:  
  > “Your rating and review have been successfully posted.”
- The seller is notified when a new rating or review is posted on their profile.
- Other buyers can view the seller’s ratings and reviews before making a purchase decision.

---

## IX. Seller Message Notification

### User Story:
As a seller, I want to be notified when someone sends me a message about my item so that I can respond promptly.

### Acceptance Criteria:
- When a buyer sends a message about the seller’s listed item, the system triggers a **notification** for the seller.
- The seller receives the notification through multiple channels (e.g., in-app notification, email, or SMS).
- The notification includes key details such as the buyer’s name and the item being inquired about.
- The seller can click the notification to be directed to the messaging interface to respond.
- If the message delivery or notification fails, the system displays:  
  > “Message notification could not be delivered. Please check your connection or settings.”

---

## X. Secure Online Payment

### User Story:
As a user, I want to securely pay for items online so that I can complete transactions without worries.

### Acceptance Criteria:
- After selecting an item, the user proceeds to **checkout** by clicking the **"Buy Now"** or **"Proceed to Payment"** button.
- The system provides **secure payment options** such as credit/debit card, mobile payments, or online wallets.
- User selects their preferred **payment method** and enters the required payment details.
- The system **encrypts payment information** to ensure security during the transaction.
- User clicks **"Confirm Payment"** to complete the transaction.
- If the payment is successful, the system displays:  
  > “Payment successful. Your order has been placed.”
- If the payment fails, the system notifies the user:  
  > “Payment failed. Please try again or use a different payment method.”
- The system sends a receipt and confirmation via **email** or **SMS**.
- The user can view the **payment history** and transaction details in their account under **“Order History”**.

---
