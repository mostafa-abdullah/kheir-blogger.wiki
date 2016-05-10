Admins are considered to be validators as well. However, they have more privileges
###### - Toggle Validator privilege
- Route: `volunteer/{id}/validate`
    - `id`: volunteer id
- Method: GET
- Authentication: Admin

###### - Organization Deletion
- Route: `organization/{id}`
    - `id`: organization id
- Method: DELETE
- Effect: Specified organization will be (soft) deleted and all its upcoming events will be (permanently) deleted
- Authentication: Admin

###### - View organizations
- Route: `organizations`
- Method: GET
- Returned View: `admin.view-organizations`
- Authentication: Validator

###### - Ban volunteer
- Route: `volunteer/{id}/ban`
    - `id`: volunteer id
- Method: GET
- Authentication: Validator

###### - View feedbacks
- Route: `feedbacks`
- Method: GET
- Returned View: `admin.feedback`
- Authentication: Validator

###### - View event review reports
- Route: `review/reports/event`
- Method: GET
- Returned View: `admin.event-review-reports`
- Authentication: Validator

###### - Toggle event review report _viewed_ property
- Route: `review/reports/event/{id}/{viewed?}`
    - `id`: event review id
    - `viewed`: 1 for mark as _viewed_ and 0 for mark as _unviewed_
- Method: POST
- Authentication: Validator

###### - Delete event post
- Route: `event/{id}/post/{p_id}/destroy`
     - `id`: event id
     - `p_id`: post id
- Method: DELETE
- Authentication: Validator

###### - Delete organization review
- Route: `organization/{id}/review/{r_id}`
     - `id`: organization id
     - `r_id`: review id
- Method: DELETE
- Effect: review will be deleted
- Authentication: Validator

###### - Delete event review
- Route: `event/{id}/review/{r_id}`
     - `id`: event id
     - `r_id`: review id
- Method: DELETE
- Effect: review will be deleted
- Authentication: Validator