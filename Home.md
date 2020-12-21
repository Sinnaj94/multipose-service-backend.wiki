Welcome to the multipose-service-backend wiki!

Here we present the available Routes:

# MoCap API
Motion Capturing from single RGB-Video

## Version: 1

### /jobs/

#### GET
##### Summary

Get all jobs from the current user

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| result_code | query |  | No | integer |
| X-Fields | header | An optional fields mask | No | string (mask) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Success | [ [Job](#job) ] |
| 401 | The user is not permitted to do this action |  |

#### POST
##### Summary

Post a new Job

##### Description

The job will be added to the worker queue afterwards.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| name | formData |  | No | string |
| tags | formData |  | No | [ string ] |
| video | formData | Video file in mp4 format | No | file |
| X-Fields | header | An optional fields mask | No | string (mask) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Success | [Job](#job) |
| 401 | The user is not permitted to do this action |  |

### /jobs/bookmarks

#### GET
##### Summary

Return all bookmarks saved by the authorized user

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| tags[] | query |  | No | [ string ] |
| X-Fields | header | An optional fields mask | No | string (mask) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Success | [ [Job](#job) ] |
| 401 | The user is not permitted to do this action |  |

### /jobs/bookmarks/{id}

#### DELETE
##### Summary

'Delete a job with a given id from own bookmarks

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | The user is not permitted to do this action |
| 401 | The user is not permitted to do this action |

#### POST
##### Summary

Store a job with a given id in own bookmarks

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | The user is not permitted to do this action |
| 401 | The user is not permitted to do this action |

### /jobs/failed

#### DELETE
##### Summary

Remove all failed bookmarks of a user

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | All failed jobs deleted |
| 401 | The user is not permitted to do this action |

### /jobs/statistics

#### GET
##### Summary

Get statistics for all jobs of a user - how many success, how many pending, how many failed

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| X-Fields | header | An optional fields mask | No | string (mask) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Success | [JobStatistics](#jobstatistics) |

### /jobs/{id}

#### GET
##### Summary

Get a job by a given id

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |
| X-Fields | header | An optional fields mask | No | string (mask) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Success | [Job](#job) |
| 401 | The user is not permitted to do this action |  |
| 404 | A job with the given id was not found |  |

#### DELETE
##### Summary

Delete a job by a given id

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Return the new job |
| 401 | The user is not permitted to do this action |
| 404 | A job with the given id was not found |

### /jobs/{id}/source_video

#### GET
##### Summary

Get the Source video for a Job by an id

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Return video file |
| 404 | Not found |

### /jobs/{id}/status

#### GET
##### Summary

Get a Status for a Job by an id

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |
| X-Fields | header | An optional fields mask | No | string (mask) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Success | [Status](#status) |
| 401 | The user is not permitted to do this action |  |
| 404 | A job with the given id was not found |  |

### /jobs/{id}/thumbnail

#### GET
##### Summary

Get a thumbnail for a Job by an id

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Return video file |

### /jobs/{id}/upload

#### PUT
##### Summary

Upload a video for a specific job, it will automatically enqueue in the analysis

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |
| video | formData | Video File in mp4 format | Yes | file |
| X-Fields | header | An optional fields mask | No | string (mask) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Success | [Job](#job) |
| 401 | The user is not permitted to do this action |  |
| 404 | Job not found |  |
| 409 | The video has been uploaded already |  |

### /posts/

#### GET
##### Summary

Returns all public job-posts

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| tags[] | query |  | No | [ string ] |
| X-Fields | header | An optional fields mask | No | string (mask) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Return the public posts |

### /posts/{id}

#### DELETE
##### Summary

delete a posted job by given ID

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |
| X-Fields | header | An optional fields mask | No | string (mask) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Success | [Job](#job) |

#### POST
##### Summary

Post a job by given id

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |
| X-Fields | header | An optional fields mask | No | string (mask) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Success | [Job](#job) |

### /results/

#### GET
##### Summary

get results for all jobs by user

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| X-Fields | header | An optional fields mask | No | string (mask) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Success | [ [Result](#result) ] |
| 401 | The user is not permitted to do this action |  |

### /results/{id}

#### GET
##### Summary

get results for a job by id

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |
| X-Fields | header | An optional fields mask | No | string (mask) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Success | [Result](#result) |
| 401 | The user is not permitted to do this action |  |
| 404 | A result with the given id was not found |  |

### /results/{id}/2d_data

#### GET
##### Summary

Deprecated

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Success |

### /results/{id}/bvh

#### GET
##### Summary

Returns bvh-Files for a result as zip (or as

##### Description

bvh, if only one person was tracked) for a job by id

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Return bvh files |

### /results/{id}/bvh/{person_id}

#### GET
##### Summary

Returns bvh-Files by person index (counting from 0) for a job by id

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |
| person_id | path |  | Yes | integer |
| border | query |  | No | integer |
| u0 | query |  | No | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Return bvh file |

### /results/{id}/output_video

#### GET
##### Summary

get result video for a job by id (visualization of joints) -- replaced by "results/{id}/render_html"

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Return video file |

### /results/{id}/render_html

#### GET
##### Summary

render interactive 3d scene for result with motion capturing data for a job by id

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |
| autorotate | query |  | No | boolean |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Success |

### /results/{id}/render_html/{person_id}

#### GET
##### Summary

render interactive 3d scene for specific person for result with motion capturing data for a job by id

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |
| person_id | path |  | Yes | integer |
| border | query |  | No | integer |
| u0 | query |  | No | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Success |

### /results/{id}/render_html_filtered

#### GET
##### Summary

render interactive 3d scene for specific person for result with motion capturing data for a job by id - replaced by render_html

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |
| border | query |  | No | integer |
| u0 | query |  | No | integer |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Success |

### /status/

#### GET
##### Summary

Get information about this API

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Success |

### /users/

#### GET
##### Summary

Get all registered users

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| X-Fields | header | An optional fields mask | No | string (mask) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Success | [ [User](#user) ] |

#### POST
##### Summary

Register a new user

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| username | formData |  | Yes | string |
| password | formData |  | Yes | string |
| X-Fields | header | An optional fields mask | No | string (mask) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | User successfully created |
| 409 | A user with given username already exists |

### /users/login

#### GET
##### Summary

Perform a login for a user and get current data

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Success |

### /users/token

#### GET
##### Summary

Get a token for a user that will last 60 days

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Return token which is valid for 5184000 seconds |
| 401 | The user is not permitted to do this action |

### /users/{id}

#### GET
##### Summary

Get user information by an id

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |
| X-Fields | header | An optional fields mask | No | string (mask) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Return user with given id |
| 404 | The user with given id does not exist |

### /users/{id}/metadata

#### PUT
##### Summary

Put user metadata an id

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer |
| prename | query |  | No | string |
| surname | query |  | No | string |
| email | query |  | No | string |
| website | query |  | No | string |
| X-Fields | header | An optional fields mask | No | string (mask) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Success | [UserMetadata](#usermetadata) |

### Models

#### User

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | string |  | No |
| username | string |  | No |
| registration_date | dateTime |  | No |
| user_metadata | [UserMetadata](#usermetadata) |  | No |

#### UserMetadata

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| prename | string |  | No |
| surname | string |  | No |
| website | string |  | No |
| email | string |  | No |

#### Job

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | string |  | No |
| user | [User](#user) |  | No |
| name | string |  | No |
| tags | [Tag](#tag) |  | No |
| num_bookmarks | object |  | No |
| bookmarked | object |  | No |
| public | boolean |  | No |
| video_uploaded | boolean |  | No |
| date_updated | dateTime |  | No |
| upload_job_url | string |  | No |
| input_video_url | string |  | No |
| thumbnail_url | string |  | No |
| result | [Result](#result) |  | No |

#### Tag

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| text | string |  | No |

#### Result

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | integer |  | No |
| max_people | integer |  | No |
| result_code | integer | Result Code - Success: 1; Failure: 0; Pending: -1 | No |
| date | dateTime |  | No |
| output_video_url | string |  | No |
| output_bvh | string |  | No |
| render_url | string |  | No |

#### Status

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| finished | boolean |  | No |
| stage | [Stage](#stage) |  | No |
| problem | boolean |  | No |

#### Stage

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| progress | number |  | No |
| name | string |  | No |

#### JobStatistics

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| success | integer |  | No |
| pending | integer |  | No |
| failed | integer |  | No |