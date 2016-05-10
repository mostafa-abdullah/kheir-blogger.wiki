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
- Authentication: Website user

###### - Events
- Route: `organization/{id}/events`
    - `id`: organization id
- Method: GET
- Returned View: `event.index`
- Authentication: Website user

###### - Reviews
- Route: `organization/{id}/reviews`
    - `id`: organization id
- Method: GET
- Returned View: `organization.review.index`
- Authentication: Website user

###### - Recommendations
- Route: `organization/{id}/recommendations`
    - `id`: organization id
- Method: GET
- Returned View: `organization.recommendation.index`
- Authentication: Organization

##### 2. Organization Update
###### - Edit page
- Route: `organization/{id}/edit`
    - `id`: organization id
- Method: GET
- Returned View: `organization.edit`
- Purpose: Update the information of the organization
- Authentication: Organization

###### - Update request
- Route: `organization/{id}`
    - `id`: organization id
- Method: PATCH
- Body: `name`, `email`, `bio`, `slogan`, `phone`, `location`
- Effect: Information of the organization will be updated
- Authentication: Organization

##### 3. Organization Deletion
- Route: `organization/{id}`
    - `id`: organization id
- Method: DELETE
- Effect: Specified organization will be (soft) deleted and all its upcoming events will be (permanently) deleted
- Authentication: Admin

---
#### Volunteer Interaction with Organization
The following functionalities are available only for volunteers

##### 1. Organization Subscription
###### - Volunteer subscribes for an organization
- Route: `organization/{id}/subscribe`
    - `id`: organization id
- Method: GET
- Effect: Volunteer will be subscribed for an organization receiving notifications about its new events
- Authentication: Volunteer

###### - Volunteer unsubscribes from an organization
- Route: `organization/{id}/unsubscribe`
    - `id`: organization id
- Method: GET
- Effect: Volunteer will be unsubscribed from an organization and will stop receiving notifications about its new events
- Authentication: Volunteer

##### 2. Organization Recommendation
###### - Recommendation page
- Route: `organization/{id}/recommend`
    - `id`: organization id
- Method: GET
- Returned View: `organization.recommendation.create`
- Authentication: Volunteer

###### - Recommendation Request
- Route: `organization/{id}/recommend`
    - `id`: organization id
- Method: POST
- Body: `recommendation`
- Effect: Recommendation will be sent to the specified organization
- Authentication: Volunteer

##### 3. Organization Reviewing
###### - Create page
- Route: `organization/{id}/review/{r_id}/create`
     - `id`: organization id
     - `r_id`: review id
- Method: GET
- Returned View: `organization.review.create`
- Authentication: Volunteer

###### - Store request
- Route: `organization/{id}/review/{r_id}`
     - `id`: organization id
     - `r_id`: review id
- Method: POST
- Effect: review will be created and added to the database
- Authentication: Volunteer

###### - Edit page
- Route: `organization/{id}/review/{r_id}/edit`
     - `id`: organization id
     - `r_id`: review id
- Method: GET
- Returned View: `organization.review.edit`
- Authentication: Volunteer

###### - Update request
- Route: `organization/{id}/review/{r_id}`
     - `id`: organization id
     - `r_id`: review id
- Method: PATCH
- Effect: review will be updated
- Authentication: Volunteer

###### - Deletion review
- Route: `organization/{id}/review/{r_id}`
     - `id`: organization id
     - `r_id`: review id
- Method: DELETE
- Effect: review will be deleted
- Authentication: Validator

###### - Report review
- Route: `organization/{id}/review/{r_id}/report`
     - `id`: organization id
     - `r_id`: review id
- Method: GET
- Effect: reports on this review will be incremented
- Authentication: Volunteer

##### 4. Organization Blocking
###### - Volunteer blocks an organization
- Route: `organization/{id}/block`
    - `id`: organization id
- Method: GET
- Effect: Volunteer will not get notifications from the specified organization
- Authentication: Volunteer

###### - Volunteer unblocks an organization
- Route: `organization/{id}/block`
    - `id`: organization id
- Method: GET
- Effect: Volunteer can get notifications from the specified organization
- Authentication: Volunteer