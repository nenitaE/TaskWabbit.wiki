## Home (Scott)
Allows a logged out user to search for a task they want done.
Allows a logged in user to search for and begin to create a new task.

Method: GET

Blueprint("home", __name__, url_prefix="")

URL: @bp.route("/", methods=["GET"])

Successful Response

Status Code: 200
Content-Type: application/json
No Body


## Choose a TaskType (Scott)
Returns all the tasktypes
* Request

Method: GET

Blueprint("tasktypes", __name__, url_prefix="/tasktypes")

URL: @bp.route("/", methods=["GET"])

Body: none

Successful Response

Status Code: 200
Headers: 
  Content-Type: application/json


## Task Details (Julie)
Method: Get

Returns all the task details (including the taskers profile details tiles).

Require Authentication: true

Request
Method: GET

URL: /:tasker_id/taskertasktypes

Body: none

Successful Response

## Reviews (Imran)
Get all Reviews written by the current user.

Require Auth: true

Request:
  Method: Get
  URL: /reviews/:userId

Successful Response

Status Code: 200

Headers:
  Content-Type: application/json

## Get all Reviews by a Tasker's id (Imran)
Returns all the reviews that belong to a tasker specified by id.

Require Authentication: false

Request
Method: GET

URL: /reviews/:tasker_id

Body: none

Successful Response

Status Code: 200

Headers:
Content-Type: application/json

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

## Tasker profile (Nenita & Scott)
Manage Tasker profile
Require Auth: true
Require proper authorization: Profile must belong to the current user/tasker

Request

Method: GET

URL: /:tasker_id/profile

Body: none

Successful Response

Status Code: 200

Headers:
Content-Type: application/json

## Add a new TaskType (Nenita & Scott)
Tasker can select a new tasktype they would like to perform.  This will create a new row in the TaskerTaskTypes table.

Require Auth: true

Request

Method: POST

URL: /:tasker_id/:taskType_id

Headers:

Content-Type: application/json

## Edit a TaskType (Nenita & Scott)
Return a list of tasktypes the tasker is willing to perform and update hourlyrate in TaskerTaskTypes table.

Require Authentication: true

Request

Method: PUT

URL: /tasktypes/:tasker_id

Headers:

Content-Type: application/json

## Delete a TaskType (Nenita & Scott)
Delete tasktype from the TaskerTaskTypes that the tasker is no longer willing to perform (should also remove that hourlyrate from the TaskerTaskTypes table).

Require Authentication: true

Request

Method: DELETE

URL: /:tasker_id/:taskType_id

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






