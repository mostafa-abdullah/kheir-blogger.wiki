### Contents
- [Homepage] (https://github.com/mostafa-abdullah/kheir-blogger/wiki/General#homepage)
- [Organization Authentication] (https://github.com/mostafa-abdullah/kheir-blogger/wiki/General#organization-authentication)
- [Volunteer Authentication] (https://github.com/mostafa-abdullah/kheir-blogger/wiki/General#volunteer-authentication)

---
#### Homepage
- Route: `/` or `home`.
- Method: GET.
- Returned View: `home` for logged-in volunteers/organizations and `welcome` for anyone else.

---
#### Organization Authentication
##### 1. Organization Login
###### - Login page
- Route: `login_organization`.
- Method: GET.
- Returned View: `auth.login_organization`.

###### - Login request
- Route: `login_organization`.
- Method: POST.
- Body: `email`, `password`.
- Effect: Organization will be logged-in and redirected to homepage.

##### 2. Organization Registration
###### - Register page
- Route: `register_organization`.
- Method: GET.
- Returned View: `auth.register_organization`.

###### - Register request
- Route: `register_organization`.
- Method: POST.
- Body: `name`, `email`, `password`, `password_confirmation`.
- Effect: Organization will be registered, logged-in and redirected to homepage.

##### 3. Organization Logout
- Route: `logout_organization`.
- Method: GET.
- Effect: Organization will be logged out and a redirection for the welcome page will occur.

##### 4. Organization Password Reset
###### - Forget password page
- Route: `password_organization/reset`.
- Method: GET.
- Returned View: `auth.passwords.email_organization`.
- Purpose: Submit email to send a password reset link to.

###### - Forget password request
- Route: `password_organization/email`.
- Method: POST.
- Body: `email`.
- Effect: A password reset link will be sent to the specified email.

###### - Reset Password page
- Route: `password_organization/reset/{token?}`.
- Method: GET.
- Returned View: `auth.passwords.reset_organization`.
- Purpose: Submit a new password for the organization.

###### - Reset Password request
- Route: `password_organization/reset`.
- Method: POST.
- Body: `email`, `password`, `password_confirmation`.
- Effect: Organization's password will be updated with the new password.

---
#### Volunteer Authentication
##### 1. Volunteer Login
###### - Login page
- Route: `login`.
- Method: GET.
- Returned View: `auth.login`.

###### - Login request
- Route: `login`.
- Method: POST.
- Body: `email`, `password`.
- Effect: Volunteer will be logged-in and redirected to homepage.

##### 2. Volunteer Registration
###### - Register page
- Route: `register`.
- Method: GET.
- Returned View: `auth.register`.

###### - Register request
- Route: `register`.
- Method: POST.
- Body: `first_name`, `last_name`, `email`, `password`, `password_confirmation`.
- Effect: Volunteer will be registered, logged-in and redirected to homepage.

##### 3. Volunteer Logout
- Route: `logout`.
- Method: GET.
- Effect: Volunteer will be logged out and a redirection for the welcome page will occur.

##### 4. Volunteer Password Reset
###### - Forget password page
- Route: `password/reset`.
- Method: GET.
- Returned View: `auth.passwords.email`.
- Purpose: Submit email to send a password reset link to.

###### - Forget password request
- Route: `password/email`.
- Method: POST.
- Body: `email`.
- Effect: A password reset link will be sent to the specified email.

###### - Reset Password page
- Route: `password/reset/{token?}`.
- Method: GET.
- Returned View: `auth.passwords.reset`.
- Purpose: Submit a new password for the volunteer.

###### - Reset Password request
- Route: `password/reset`.
- Method: POST.
- Body: `email`, `password`, `password_confirmation`.
- Effect: Volunteer's password will be updated with the new password.