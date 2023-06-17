# User Registration and Authentication Module

This module focuses on user security and offers a secure environment for contractors and salespeople to register and log in. It provides functionality for secure registration, secure login, and profile access control.

## Features

- **User Registration**: New users, either contractors or salespeople, can register themselves with necessary information.
- **User Authentication**: Registered users can securely log in using their credentials.
- **Two-Factor Authentication (2FA)**: For enhanced security, users can opt for two-factor authentication.
- **Password Reset**: Allows users to reset their forgotten password through a secure process.
- **Profile Access Control**: Controls the visibility and editability of user profiles.
- **Logout Functionality**: Lets users securely log out, ending their current session.
- **Email Verification**: Ensures the user's email is valid and belongs to them by sending a confirmation link.
- **Account Management by Admin**: Enables administrators to manage user accounts including activating and deactivating users.
- **Password Change**: Lets users change their current password.
- **Auto Logout**: Automatically logs users out after a period of inactivity.
- **Account Recovery**: Provides a process for users to recover their account in case it gets compromised.
- **Unrecognized Login Notification**: Sends users a notification if there's a login attempt from an unrecognized device or location.


## Required Webpages/UI

1. **[Registration Page](Registration-Page.md)**: This page will be used for registering new users, both contractors and salespeople.
   
2. **[Login Page](Login-Page.md)**: This page will be used by registered users to log in.
   
3. **[Two-Factor Authentication Page](Two-Factor-Authentication-Page.md)**: This page will handle the two-factor authentication process.
   
4. **[Password Reset Page](Password-Reset-Page.md)**: This page will guide users to reset their forgotten password.
   
5. **[User Profile Page](User-Profile-Page.md)**: This page will show users' profile information and provide editability.
   
6. **[Logout Confirmation Page](Logout-Confirmation-Page.md)**: This page will confirm successful logouts.
   
7. **[Email Verification Page](Email-Verification-Page.md)**: This page will handle the process of email verification.
   
8. **[Admin Management Page](Admin-Management-Page.md)**: This page, accessible by admins, will be used for managing user accounts.
   
9. **[Password Change Page](Password-Change-Page.md)**: This page will be used by users to change their password.
   
10. **[Account Recovery Page](Account-Recovery-Page.md)**: This page will guide users to recover their compromised accounts.
   
11. **[Unrecognized Login Notification Page](Unrecognized-Login-Notification-Page.md)**: This page will inform users about unrecognized login attempts.

Each link will redirect you to a detailed description of the respective user interface.


## API Endpoints

Detailed API documentation can be found [here](User_Registration_and_Authentication_API_Documentation.md).

## Database Schema

Database schema related to this module can be found [here](User_Registration_and_Authentication_Database_Schema.md).

## User Stories

1. **New Contractor Registration**
   As a new contractor, I want to register myself on the platform, so that I can start offering my services.
   - **Acceptance Criteria**
     - I can provide all necessary information, such as name, contact details, skills, and payment preferences.
     - I receive confirmation that my registration is successful.
     - I am redirected to my newly created profile page.

2. **New Salesperson Registration**
   As a new salesperson, I want to register myself on the platform, so that I can start selling products.
   - **Acceptance Criteria**
     - I can provide all required information, such as name, contact details, sales targets, and commission rates.
     - I receive confirmation that my registration is successful.
     - I am redirected to my newly created profile page.

3. **Contractor Login**
   As an existing contractor, I want to log in securely to the platform, so that I can access my profile and manage my services.
   - **Acceptance Criteria**
     - I can enter my login credentials.
     - I am taken to my profile page upon successful login.
     - If my login credentials are incorrect, I receive an error message.

4. **Salesperson Login**
   As an existing salesperson, I want to log in securely to the platform, so that I can access my profile and manage my sales performance.
   - **Acceptance Criteria**
     - I can enter my login credentials.
     - I am taken to my profile page upon successful login.
     - If my login credentials are incorrect, I receive an error message.

5. **Two-Factor Authentication**
   As a contractor or salesperson, I want to use two-factor authentication, so that my account is more secure.
   - **Acceptance Criteria**
     - I can opt in for two-factor authentication during registration or through my account settings.
     - I receive a secondary verification prompt (like a text message or email) after entering my login credentials.
     - I am only able to log in after successfully completing the two-factor authentication.

6. **Profile Access Control**
   As a contractor or salesperson, I want my profile information to be secure and only accessible to authorized users, so that my personal information isn't misused.
   - **Acceptance Criteria**
     - My profile information is hidden from unauthorized users.
     - I can edit my own profile information.
     - Administrators can access and manage my profile information when necessary.

7. **Password Reset**
   As a contractor or salesperson, I want to be able to reset my password, in case I forget it.
   - **Acceptance Criteria**
     - I can click on a "forgot password" link on the login page.
     - I can enter my email address to receive a password reset link.
     - I can use the link to reset my password and regain access to my account.

8. **Logout**
   As a contractor or salesperson, I want to be able to log out from the platform, so I can ensure my account is not misused.
   - **Acceptance Criteria**
     - I can find and click on a "log out" button from any page.
     - I am taken to the home page or login page after successfully logging out.

9. **Email Verification**
   As a contractor or salesperson, I want to receive a confirmation email after registration, so I can verify my email address.
   - **Acceptance Criteria**
     - I receive an email at the address I registered with.
     - The email contains a link or button to confirm my email address.
     - My email is marked as verified in my profile after clicking on the link.

10. **Account Management by Admin**
    As an administrator, I want to have the ability to deactivate or reactivate user accounts, so I can manage users violating our terms of service.
    - **Acceptance Criteria**
      - I can see an option to deactivate or reactivate users from the admin panel.
      - I receive confirmation that the user status has been updated.

11. **Password Change**
    As a contractor or salesperson, I want to have the option to change my password, so I can maintain the security of my account.
    - **Acceptance Criteria**
      - I can find and click on a "change password" option in my profile settings.
      - I can enter my current password and the new password.
      - I receive confirmation that my password has been updated.

12. **Auto Logout**
    As a contractor or salesperson, I want the system to log me out automatically after a period of inactivity, so my account remains secure even if I forget to log out.
    - **Acceptance Criteria**
      - If I am inactive for a specified duration (e.g., 15 minutes), the system automatically logs me out.
      - I am redirected to the login page with a message indicating that I've been logged out due to inactivity.

13. **Account Recovery**
    As a contractor or salesperson, I want to be able to recover my account if it gets hacked, so I can regain control.
    - **Acceptance Criteria**
      - I can report an account security issue to the administrator.
      - I can provide necessary identity verification to prove my ownership of the account.
      - The administrator can assist in resetting my account credentials and restoring access.

14. **Unrecognized Login Notification**
    As a contractor or salesperson, I want to be notified if there's an attempt to log into my account from an unrecognized device or location, so I can keep my account safe.
    - **Acceptance Criteria**
      - If my account is accessed from an unrecognized device or location, I receive an email notification.
      - The notification includes details of the login attempt and steps to secure my account if it wasn't me.

