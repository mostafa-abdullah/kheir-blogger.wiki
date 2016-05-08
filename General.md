#### Homepage
- Route: `/` or `/home`
- Method: GET
- Returned View: `home` for logged-in volunteers/organizations and `welcome` for anyone else.

#### Organization Authentication
##### 1. Organization Login
###### - Login page
- Route: `/login_organization`.
- Method: GET.
- Returned View: `auth.login_organization`.
- Authenticated volunteers/organizations will be redirected to their homepage.

###### - Login request
- Route: `/login_organization`.
- Method: POST.
- Body: `email`, `password`.
- If authentication is successful, organization will be logged-in and redirected to homepage.

##### 2. Organization Registration
###### - Register page
- Route: `/register_organization`.
- Method: GET.
- Returned View: `auth.register_organization`.
- Authenticated volunteers/organizations will be redirected to their homepage.

###### - Register request
- Route: `/register_organization`.
- Method: POST.
- Body: `name`, `email`, `password`, `password_confirmation`.
- If registration is successful, organization will be logged-in and redirected to homepage.

##### 3. Organization Logout
- Route: `/logout_organization`.
- Method: GET.
- If logout is successful, a redirection for the welcome page will occur.

##### 4. Organization Password Reset
###### - Reset page to get email
