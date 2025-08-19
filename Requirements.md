# Chapter 3: Requirements

## 3.1 Functional Requirements

### 1. User Registration and Authentication
- Users must be able to register with an email and password.
- Users should be able to log in and log out securely.
- Password recovery functionality.

### 2. User Profiles
- Users can create and edit their profiles.
- Users can view other users’ profiles.

### 3. Listing Items
- Users can create listings for items they want to sell.
- Each listing must include item details (title, description, category, price, condition, photos).
- Users can edit or delete their listings.

### 4. Searching and Browsing
- Users can search for items based on keywords.
- Users can filter search results by category, price range, condition, etc.
- Users can sort search results by relevance, price, date listed, etc.

### 5. Item Details Page
- Users can view detailed information about an item.
- Users can see seller information and contact the seller.

### 6. Messaging System
- Users can send and receive messages regarding items.
- Notifications for new messages.

### 7. Reviews and Ratings
- Users can rate and review sellers after a transaction.
- Users can view ratings and reviews of sellers.

### 8. Transaction Management
- Users can mark items as sold.
- Users can track their buying and selling history.

### 9. Payment Integration
- Support for online payments.
- Secure payment processing.

## 3.2 Non-Functional Requirements

### 1. Two-Factor Authentication (2FA) Options
- Users must complete an additional verification step during login, which adds a layer of security beyond just a password.
- Support for 2FA methods such as:
  - **SMS Verification**: A one-time code is sent to the user’s registered phone number.
  - **Email Verification**: A one-time code or verification link is sent to the user’s registered email address.
  - **Authenticator App**: Users can use authenticator apps (e.g., Google Authenticator) to generate time-based one-time passcodes.

### 2. Push Notifications
- The system will send a notification upon receiving a message.
- Showing offer and discount or best deal notifications.

### 3. Performance
- The system should handle multiple concurrent users.
- The response time must be less than 1 second.
- Search function must show results within 200ms.

### 4. Security
- Secure user authentication.
- System must have a secure online-based payment system.
- User data, including personal information and communication records, should be encrypted both during transmission and at rest.
- Regular security audits.
