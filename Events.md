### Contents
- [Event Page] (https://github.com/mostafa-abdullah/kheir-blogger/wiki/Volunteers#event-page)
- [Organization Control] (https://github.com/mostafa-abdullah/kheir-blogger/wiki/Volunteers#organization-control)
- [Volunteer Interaction] (https://github.com/mostafa-abdullah/kheir-blogger/wiki/Volunteers#volunteer-interaction)

---
#### Event Page
##### 1. Main Page
- Route: `event/{id}`
    - `id`: event id
- Method: GET
- Returned View: `event.show`
- Authentication: Website user

##### 2. Event Post
###### - Create page
- Route: `event/{id}/post/create`
     - `id`: event id
- Method: GET
- Returned View: `event.post.create`
- Purpose: Create a new post
- Authentication: Organization

###### - Store request
- Route: `event/{id}/post`
     - `id`: event id
- Method: POST
- Effect: Post is created and stored in the database
- Authentication: Organization

###### - Edit page
- Route: `event/{id}/post/create`
     - `id`: event id
- Method: GET
- Returned View: `event.post.edit` 
- Purpose: Update a post
- Authentication: Organization

###### - Update request
- Route: `event/{id}/post/{p_id}`
     - `id`: event id
     - `p_id`: post id
- Method: PATCH
- Effect: Post is updated
- Authentication: Organization

###### - Delete event post
- Route: `event/{id}/post/{p_id}/destroy`
     - `id`: event id
     - `p_id`: post id
- Method: DELETE
- Authentication: Organization

##### 3. Event Question
###### - Show single question
- Route: `event/{id}/question/{q_id}`
    - `id`: event id
    - `q_id`: question id
- Method: GET
- Returned View: `event.question.show`
- Authentication: Website user, Question must be answered

###### - Ask page
- Route: `event/{id}/question/create`
    - `id`: event id
- Method: GET
- Returned View: `event.question.create`
- Authentication: Volunteer

###### - Ask request
- Route: `event/{id}/question`
    - `id`: event id
- Method: POST
- Authentication: Volunteer

###### - Answer page
- Route: `event/{id}/question/answer`
    - `id`: event id
- Returned View: `event.question.answer`
- Method: GET
- Authentication: Organization

###### - Answer request
- Route: `event/{id}/question/{q_id}/answer`
    - `id`: event id
    - `q_id`: question id
- Method: POST
- Authentication: Organization

##### 4. Event Review
###### - Create page
- Route: `event/{id}/review/create`
     - `id`: organization id
     - `r_id`: review id
- Method: GET
- Returned View: `event.review.create`
- Authentication: Volunteer

###### - Store request
- Route: `event/{id}/review`
     - `id`: event id
- Method: POST
- Effect: review will be created and added to the database
- Authentication: Volunteer

###### - Edit page
- Route: `event/{id}/review/{r_id}/edit`
     - `id`: event id
- Method: GET
- Returned View: `event.review.edit`
- Authentication: Volunteer

###### - Update request
- Route: `event/{id}/review/{r_id}`
     - `id`: event id
     - `r_id`: review id
- Method: PATCH
- Effect: review will be updated
- Authentication: Volunteer

###### - Report review
- Route: `event/{id}/review/{r_id}/report`
     - `id`: event id
     - `r_id`: review id
- Method: GET
- Effect: reports on this review will be incremented
- Authentication: Volunteer

##### 5. Event Gallery
###### - Add photos page
- Route: `event/{id}/gallery/upload`
    - `id`: event id
- Method: GET
- Returned View: `event.gallery.upload`
- Purpose: upload some photos to be added to the event gallery
- Authentication: Organization

###### - Add photos request
- Route: `event/{id}/gallery/upload`
    - `id`: event id
- Method: POST
- Returned View: `event.gallery.caption`
- Effect: photos are uploaded on the server in a temp directory. Captions for photos are needed
- Authentication: Organization

###### - Store photos request
- Route: `event/{id}/gallery`
    - `id`: event id
- Method: POST
- Effect: Photos are added to event gallery with captions
- Authentication: Organization

###### - Edit photo caption page
- Route: `event/{id}/gallery/{photo_id}/edit`
    - `id`: event id
    - `photo_id`: photo id
- Method: GET
- Returned View: `event.gallery.edit`
- Authentication: Organization

###### - Update photo caption request
- Route: `event/{id}/gallery/{photo_id}`
    - `id`: event id
    - `photo_id`: photo id
- Method: PATCH
- Effect: photo caption is updated
- Authentication: Organization

###### - Delete photo
- Route: `event/{id}/gallery/{photo_id}`
    - `id`: event id
    - `photo_id`: photo id
- Method: DELETE
- Authentication: Organization

---
#### Organization Control
##### 1. Create Event
###### - Create page
- Route: `event/create`
- Method: GET
- Returned View: `event.create`
- Purpose: Create a new event
- Authentication: Organization

###### - Store request
- Route: `event`
- Method: POST
- Effect: Event will be created and stored in the databse
- Authentication: Organization

##### 2. Update Event
###### - Edit page
- Route: `event/{id}/edit`
    - `id`: event id
- Method: GET
- Returned View: `event.edit`
- Purpose: Update information of the event
- Authentication: Organization

###### - Update request
- Route: `event/{id}`
    - `id`: event id
- Method: PATCH
- Effect: Event information will be updated
- Authentication: Organization

##### 3. Cancel Event
- Route: `event/{id}/cancel`
    - `id`: event id
- Method: DELETE
- Authentication: Organization

---
#### Volunteer Interaction
##### 1. Event Following
###### - Follow event
- Route: `event/{id}/follow`
     - `id`: event id
- Method: GET
- Effect: The volunteer is now following the event receiving all related notifications
- Authentication: Volunteer

###### - Unfollow event
- Route: `event/{id}/unfollow`
     - `id`: event id
- Method: GET
- Effect: The volunteer will stop receiving related notifications
- Authentication: Volunteer

##### 2. Event Registration
###### - Register for event
- Route: `event/{id}/register`
     - `id`: event id
- Method: GET
- Effect: The volunteer is now registered for the event, will receive related notifications and will be asked for attendance confirmation when the event ends
- Authentication: Volunteer

###### - Unregister from event
- Route: `event/{id}/unregister`
     - `id`: event id
- Effect: The voluneer will stop receving related notifications
- Method: GET
- Authentication: Volunteer

##### 3. Event Attendance Confirmation
###### - Attend event
- Route: `event/{id}/attend`
     - `id`: event id
- Method: GET
- Effect: The volunteer will be considered as event attendee
- Authentication: Volunteer

###### - unattend event
- Route: `event/{id}/unattend`
     - `id`: event id
- Method: GET
- Effect: The volunteer will be considered that he/she didn't attend the event
- Authentication: Volunteer



