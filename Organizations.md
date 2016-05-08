### Contents
- [Organization Main Functionalities] (https://github.com/mostafa-abdullah/kheir-blogger/wiki/Organizations#organization-main-functionalities)
- [Volunteer Interaction with Organization] (https://github.com/mostafa-abdullah/kheir-blogger/wiki/Organizations#volunteer-interaction-with-organization)

---
#### Organization Main Functionalities
##### 1. Organization Profile
###### - Main profile
- Route: `organization/{id}`.
    - `id`: organization id.
- Method: GET.
- Returned View: `organization.show`.

###### - Events
- Route: `organization/{id}/events`.
    - `id`: organization id.
- Method: GET.
- Returned View: `event.index`.

###### - Reviews
- Route: `organization/{id}/reviews`.
    - `id`: organization id.
- Method: GET.
- Returned View: `organization.review.index`.

###### - Recommendations
- Route: `organization/{id}/recommendations`.
    - `id`: organization id.
- Method: GET.
- Returned View: `organization.recommendation.index`.

##### 2. Organization Update
###### - Edit page
- Route: organization/{id}/edit 
    - `id`: organization id.
- Method: GET.
- Returned View: 
- Purpose: Update the information of the organization.

###### - Update request
- Route: organization/{id} 
    - `id`: organization id.
- Method: PATCH.
- Body: `name`, `email`, `bio`, `slogan`, `phone`, `location`.
- Effect: Information of the organization will be updated.

##### 3. Organization Deletion

---
#### Volunteer Interaction with Organization
The following functionalities are available only for volunteers.

##### 1. Organization Subscription
###### - Volunteer subscribes for an organization
- Route: `organization/{id}/subscribe`. 
    - `id`: organization id.
- Method: GET.
- Effect: Volunteer will be subscribed for an organization receiving notifications about its new events.

###### - Volunteer unsubscribes from an organization
- Route: `organization/{id}/unsubscribe`.
    - `id`: organization id.
- Method: GET.
- Effect: Volunteer will be unsubscribed from an organization and will stop receiving notifications about its new events.

##### 2. Organization Recommendation
###### - Recommendation page
- Route: `organization/{id}/recommend`.
    - `id`: organization id.
- Method: GET.
- Returned View: `organization.recommendation.create`.

###### - Recommendation Request
- Route: `organization/{id}/recommend`.
    - `id`: organization id.
- Method: POST.
- Body: `recommendation`.
- Effect: Recommendation will be sent to the specified organization.

##### 3. Organization Reviewing
###### - Review Page

###### - Review Request

##### 4. Organization Blocking
###### - Volunteer blocks an organization

###### - Volunteer unblocks an organization
