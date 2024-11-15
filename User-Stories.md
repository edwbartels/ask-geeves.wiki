# Account Management

As a user to Ask Geeves, I want to be able to Sign Up a new account, Log In an existing account, Sign Out from an existing account, and Log In as Demo User.
From the main page, I should see "Log in" and "Sign up" links.

## Sign Up

Clicking on the "Sign up" link should open a model with a form to sign up as a new user.
The form should have the following fields:
- First name
- Last name
- Username
- Email
- Password
- Confirm password

After a successful validation, I would like to be redirected to the home page.

![signup](https://github.com/user-attachments/assets/33c0a152-5ef2-4b68-9551-dce96a34f0e1)


## Log In

Clicking on the "Log In" link should open a modal with a form to log in as an existing user.
The form should have the following fields:
- Credential (either username or email)
- Password

After a successful log in, the "Log In" and "Sign Up" buttons will be changed to a "Log Out" button.

![login](https://github.com/user-attachments/assets/ec0ddcd8-cd9f-451e-84a3-d1c7f2f1e2d6)


## Sign Out

After a successful log out, the "Log Out" button will be changed to the "Log In" and "Sign Up" buttons.

![logout](https://github.com/user-attachments/assets/6682248d-dbf1-4928-bfe5-6b3d760511c8)


## Demo User

Clicking on the "Log In" button should open the Log In modal.
There should be a "Log In as Demo User" button that will log into the site as a demo user.

# Home page

The site layout consists of a navigation bar along the top that is present on every page of the site.
The main content is split into a left sidebar and the content display area.
The sidebar contains links to the site's main features: browse all questions, browse all tags.

The home page displays an introductory message and lists the different features of the site.

# All Questions

All Questions displays a list of all the questions asked by prior users.
The default display is 15 questions per page, with links at the bottom of the page to navigate to the next page of results.

![allquestions](https://github.com/user-attachments/assets/ab1092f0-d23b-4c51-a2f2-ac84779e460c)
