# Home (Scott)
Allows a logged out user to search for a task they want done.
Allows a logged in user to search for and begin to create a new task.

Method: GET

URL: /

Successful Response

Status Code: 200
Content-Type: application/json
No Body


# Choose a TaskType (Scott)
Returns all the tasktypes
* Request

Method: GET

URL: /

Body: none

Successful Response

Status Code: 200
Headers: 
  Content-Type: application/json


# Task Details (Julie)
Method: Get

Returns all the task details (including the taskers profile details tiles).

Require Authentication: true

Request
Method: GET

URL: /taskertasktypes/:tasker_id

Body: none

Successful Response

# Reviews (Imran)
## Get All Reviews of the Current User
Get all Reviews written by the current user.

Require Auth: true

Request:
  Method: Get
  URL: /reviews/current

Successful Response

Status Code: 200

Headers:
  Content-Type: application/json

## Get all Reviews by a Tasker's id (Imran)
Returns all the reviews that belong to a tasker specified by id.

Require Authentication: false

Request
Method: GET

URL: /taskers/:tasker_id/reviews

Body: none

Successful Response

Status Code: 200

Headers:
Content-Type: application/json

## Create a Review for a Tasker based on the Tasker's id
Create and return a new review for a Tasker specified by id.

Require Authentication: true

Request

Method: POST

URL: /taskers/:tasker_id/reviews

Headers:

Content-Type: application/json

Body:
    ```json
    {
      "review": "This was an awesome tasker!",
      "stars": 5,
    }
    ```

## Edit a Review (Imran)
Update and return an existing review.

Require Authentication: true

Require proper authorization: Review must belong to the current user

Request

Method: PUT

URL: /reviews/:reviewId

Headers:

Content-Type: application/json

## Delete a Review (Imran)
Delete an existing review.

Require Authentication: true

Require proper authorization: Review must belong to the current user

Request

Method: DELETE

URL: /reviews/:reviewId

Body: none

Successful Response

Status Code: 200

Headers:

Content-Type: application/json

# Tasker profile (Nenita & Scott)
A logged in tasker can manage their tasktypes in their tasker profile

## Get all tasktypes for the current tasker

Require Auth: true

Require proper authorization: Profile must belong to the current user/tasker

Request

Method: GET

URL: /taskertasktypes/current

Body: none

Successful Response

Status Code: 200

Headers:
Content-Type: application/json

## Add a new TaskType (Nenita & Scott)
Tasker can select and add a new tasktype they would like to perform.  (This will create a new row in the TaskerTaskTypes table.)

Require Auth: true

Request

Method: POST

URL: /taskertasktypes

Headers:

Content-Type: application/json

## Edit a TaskType (Nenita & Scott)
Returns a list of tasktypes the current logged in tasker is willing to perform and allows the current tasker to update their hourlyrate for any of the listed taskstypes (updates hourlyrate in TaskerTaskTypes table).

Require Authentication: true

Request

Method: PUT

URL: /taskertasktypes/:tasker_id

Headers:

Content-Type: application/json

## Delete a TaskType (Nenita & Scott)
Delete a tasktype that the tasker is no longer willing to perform (deletes the tasktypeId from the TaskerTaskTypes table and should also remove the associated hourlyrate from the TaskerTaskTypes table).

Require Authentication: true

Request

Method: DELETE

URL: /taskertasktypes/:taskType_id

Body: none

Successful Response

Status Code: 200

Headers:
Content-Type: application/json


## Payments (***BONUS***)
Returns the payment details for task by taskId
Require Authentication: true (both the user and tasker can view)

Request

Method: GET

URL: /payments/:task_id

Body: none

Successful Response

Status Code: 200

Headers:
Content-Type: application/json






