### Contents
- [General Interactions] (https://github.com/mostafa-abdullah/kheir-blogger/wiki/Volunteers#general-interactions)
- [Dashboard] (https://github.com/mostafa-abdullah/kheir-blogger/wiki/Volunteers#dashboard)
- [Profile] (https://github.com/mostafa-abdullah/kheir-blogger/wiki/Volunteers#profile)

---
#### General Interactions
##### 1. Challenges
###### - View all challenges
- Route: `volunteer/challenge`
- Method: GET
- Returned View: `volunteer.challenge.index`
- Authentication: Volunteer

###### - Create page
- Route: `volunteer/challenge/create`
- Method: GET
- Returned View: `volunteer.challenge.create`
- Purpose: Create a challenge for the current year challenge of the authenticated volunteer
- Authentication: Volunteer

###### - Store request
- Route: `volunteer/challenge`
- Method: POST
- Effect: current year challenge will be created
- Authentication: Volunteer

###### - Edit page
- Route: `volunteer/challenge/edit`
- Method: GET
- Returned View: `volunteer.challenge.index`
- Purpose: Update the current year challenge of the authenticated volunteer
- Authentication: Volunteer

###### - Update request
- Route: `volunteer/challenge`
- Method: PATCH
- Effect: current year challenge will be updated
- Authentication: Volunteer

###### - View current year attend events
- Route: `volunteer/challenge/achieved`
- Method: GET
- Returned View: `volunteer.challenge.achieved`
- Authentication: Volunteer

##### 2. Notifications
###### - View all notifications
- Route: `notifications`
- Method: GET
- Returned View: `volunteer.notification.show`
- Authentication: Volunteer

###### - Unread notification
- Route: `notifications`
- Method: POST
- Effect: The notification in the request will be marked as _unread_
- Authentication: Volunteer

##### 3. Send Feedback
###### - Create page
- Route: `feedback`
- Method: GET
- Returned View: `feedback`
- Purpose: Send feedback to admins and validators
- Authentication: Volunteer

###### - Store request
- Route: `feedback`
- Method: POST
- Effect: Feedback will be create and stored in the database
- Authentication: Volunteer

---
#### Dashboard
###### - Main dashboard
- Route: `dashboard`
- Method: GET
- Returned View: `volunteer.dashboard.show`
- Purpose: view relevant events and posts
- Authentication: Volunteer

###### - Interesting events
- Route: `dashboard/events`
- Method: GET
- Returned View: `volunteer.dashboard.events`
- Purpose: view events the volunteer is following, registering for or events of organizations he/she is subscribed to
- Authentication: Volunteer

###### - Subscribed organizations
- Route: `dashboard/subscribed_organizations`
- Method: GET
- Returned View: `volunteer.dashboard.subscribed-organizations`
- Purpose: view all the organizations the volunteer is subscribing for
- Authentication: Volunteer

---
#### Profile
##### 1. View Profile
- Route: `volunteer/{id}`
     - `id`: volunteer id
- Method: GET
- Returned View: `volunteer.show`
- Authentication: Volunteer

##### 2. Update Profile
###### - Edit page
- Route: `volunteer/{id}/edit`
     - `id`: volunteer id
- Method: GET
- Returned View: `volunteer.edit`
- Purpose: update profile information of the volunteer
- Authentication: Volunteer

###### - Update request
- Route: `volunteer/{id}`
     - `id`: volunteer id
- Method: PATCH
- Effect: Information of the volunteer will be updated
- Authentication: Volunteer

###### - Assign locations
- Route: `locations`
- Method: POST
- Effect: locations at which the volunteer will contribute are updated
- Authentication: Volunteer