### Contents
- [Organization Main Functionalities] (https://github.com/mostafa-abdullah/kheir-blogger/wiki/Organizations#organization-main-functionalities)
- [Volunteer Interaction with Organization] (https://github.com/mostafa-abdullah/kheir-blogger/wiki/Organizations#volunteer-interaction-with-organization)

---
#### Organization Main Functionalities
##### 1. Organization Profile
###### - Main profile
- Route: `organization/{id}`
    - `id`: organization id
- Method: GET
- Returned View: `organization.show`

###### - Events
- Route: `organization/{id}/events`
    - `id`: organization id
- Method: GET
- Returned View: `event.index`

###### - Reviews
- Route: `organization/{id}/reviews`
    - `id`: organization id
- Method: GET
- Returned View: `organization.review.index`

###### - Recommendations
- Route: `organization/{id}/recommendations`
    - `id`: organization id
- Method: GET
- Returned View: `organization.recommendation.index`

##### 2. Organization Update
###### - Edit page
- Route: `organization/{id}/edit`
    - `id`: organization id
- Method: GET
- Returned View: `organization.edit`
- Purpose: Update the information of the organization

###### - Update request
- Route: `organization/{id}`
    - `id`: organization id
- Method: PATCH
- Body: `name`, `email`, `bio`, `slogan`, `phone`, `location`
- Effect: Information of the organization will be updated

##### 3. Organization Deletion
- Route: `organization/{id}`
    - `id`: organization id
- Method: DELETE
- Effect: Specified organization will be (soft) deleted and all its upcoming events will be (permanently) deleted
 
---
#### Volunteer Interaction with Organization
The following functionalities are available only for volunteers

##### 1. Organization Subscription
###### - Volunteer subscribes for an organization
- Route: `organization/{id}/subscribe`
    - `id`: organization id
- Method: GET
- Effect: Volunteer will be subscribed for an organization receiving notifications about its new events

###### - Volunteer unsubscribes from an organization
- Route: `organization/{id}/unsubscribe`
    - `id`: organization id
- Method: GET
- Effect: Volunteer will be unsubscribed from an organization and will stop receiving notifications about its new events

##### 2. Organization Recommendation
###### - Recommendation page
- Route: `organization/{id}/recommend`
    - `id`: organization id
- Method: GET
- Returned View: `organization.recommendation.create`

###### - Recommendation Request
- Route: `organization/{id}/recommend`
    - `id`: organization id
- Method: POST
- Body: `recommendation`
- Effect: Recommendation will be sent to the specified organization

##### 3. Organization Reviewing
###### - Create page
- Route: `organization/{id}/review/{r_id}/create`
     - `id`: organization id
     - `r_id`: review id
- Method: GET
- Returned View: `organization.review.create`

###### - Store request
- Route: `organization/{id}/review/{r_id}`
     - `id`: organization id
     - `r_id`: review id
- Method: POST
- Effect: review will be created and added to the database

###### - Edit page
- Route: `organization/{id}/review/{r_id}/edit`
     - `id`: organization id
     - `r_id`: review id
- Method: GET
- Returned View: `organization.review.edit`

###### - Update request
- Route: `organization/{id}/review/{r_id}`
     - `id`: organization id
     - `r_id`: review id
- Method: PATCH
- Effect: review will be updated

###### - Deletion review
- Route: `organization/{id}/review/{r_id}`
     - `id`: organization id
     - `r_id`: review id
- Method: DELETE
- Effect: review will be deleted

###### - Report review
- Route: `organization/{id}/review/{r_id}/report`
     - `id`: organization id
     - `r_id`: review id
- Method: GET
- Effect: reports on this review will be incremented

##### 4. Organization Blocking
###### - Volunteer blocks an organization
- Route: `organization/{id}/block`
    - `id`: organization id
- Method: GET
- Effect: Volunteer will not get notifications from the specified organization

###### - Volunteer unblocks an organization
- Route: `organization/{id}/block`
    - `id`: organization id
- Method: GET
- Effect: Volunteer can get notifications from the specified organization