### Contents
- [Homepage] (https://github.com/mostafa-abdullah/kheir-blogger/wiki/General#homepage)
- [Organization Authentication] (https://github.com/mostafa-abdullah/kheir-blogger/wiki/General#organization-authentication)
- [Volunteer Authentication] (https://github.com/mostafa-abdullah/kheir-blogger/wiki/General#volunteer-authentication)
- [Search Engine] (https://github.com/mostafa-abdullah/kheir-blogger/wiki/General#search-engine)

---
#### Homepage
- Route: `/` or `home`.
- Method: GET.
- Returned View: `home` for logged-in volunteers/organizations and `welcome` for anyone else.
- Authentication: Website user

---
#### Organization Authentication
##### 1. Organization Login
###### - Login page
- Route: `login_organization`.
- Method: GET.
- Returned View: `auth.login_organization`.
- Authentication: Guest

###### - Login request
- Route: `login_organization`.
- Method: POST.
- Effect: Organization will be logged-in and redirected to homepage.
- Authentication: Guest

##### 2. Organization Registration
###### - Register page
- Route: `register_organization`.
- Method: GET.
- Returned View: `auth.register_organization`.
- Authentication: Guest

###### - Register request
- Route: `register_organization`.
- Method: POST.
- Effect: Organization will be registered, logged-in and redirected to homepage.
- Authentication: Guest

##### 3. Organization Logout
- Route: `logout_organization`.
- Method: GET.
- Effect: Organization will be logged out and a redirection for the welcome page will occur.
- Authentication: Organization

##### 4. Organization Password Reset
###### - Forget password page
- Route: `password_organization/reset`.
- Method: GET.
- Returned View: `auth.passwords.email_organization`.
- Purpose: Submit email to send a password reset link to.
- Authentication: Guest

###### - Forget password request
- Route: `password_organization/email`.
- Method: POST.
- Effect: A password reset link will be sent to the specified email.
- Authentication: Guest

###### - Reset Password page
- Route: `password_organization/reset/{token?}`.
- Method: GET.
- Returned View: `auth.passwords.reset_organization`.
- Purpose: Submit a new password for the organization.
- Authentication: Guest

###### - Reset Password request
- Route: `password_organization/reset`.
- Method: POST.
- Effect: Organization's password will be updated with the new password.
- Authentication: Guest

---
#### Volunteer Authentication
##### 1. Volunteer Login
###### - Login page
- Route: `login`.
- Method: GET.
- Returned View: `auth.login`.
- Authentication: Guest

###### - Login request
- Route: `login`.
- Method: POST.
- Effect: Volunteer will be logged-in and redirected to homepage.
- Authentication: Guest

##### 2. Volunteer Registration
###### - Register page
- Route: `register`.
- Method: GET.
- Returned View: `auth.register`.
- Authentication: Guest

###### - Register request
- Route: `register`.
- Method: POST.
- Effect: Volunteer will be registered, logged-in and redirected to homepage.
- Authentication: Guest

##### 3. Volunteer Logout
- Route: `logout`.
- Method: GET.
- Effect: Volunteer will be logged out and a redirection for the welcome page will occur.
- Authentication: Volunteer

##### 4. Volunteer Password Reset
###### - Forget password page
- Route: `password/reset`.
- Method: GET.
- Returned View: `auth.passwords.email`.
- Purpose: Submit email to send a password reset link to.
- Authentication: Guest

###### - Forget password request
- Route: `password/email`.
- Method: POST.
- Effect: A password reset link will be sent to the specified email.
- Authentication: Guest

###### - Reset Password page
- Route: `password/reset/{token?}`.
- Method: GET.
- Returned View: `auth.passwords.reset`.
- Purpose: Submit a new password for the volunteer.
- Authentication: Guest

###### - Reset Password request
- Route: `password/reset`.
- Method: POST.
- Effect: Volunteer's password will be updated with the new password.
- Authentication: Guest

---
#### Search Engine
###### - Search Query
- Route: `search`.
- Method: POST.
- Returned View: `search.result`
- Authentication: Website user