## Build Cube with Kylin Api

### 1.	Authentication
* 	Currently, Kylin uses [basic authentication](http://en.wikipedia.org/wiki/Basic_access_authentication).
* 	Add `Authorization` header to first request for authentication
* 	Or you can do a specific request by `POST http://localhost:7070/kylin/api/user/authentication`
* 	Once authenticated, client can go subsequent requests with cookies.
* 	Example
```
 	GET http://localhost:7070/kylin/api/user/authentication
 	Authorization:Basic xxxxJD124xxxGFxxxSDF
 	Content-Type: application/json;charset=UTF-8 
```

### 2.	Get details of cube. 
* 	`GET http://localhost:7070/kylin/api/cubes?cubeName={cube_name}&limit=15&offset=0`
* 	Client can find cube segment date ranges in segments information of the cube detail.
* 	Example
```
 	GET http://localhost:7070/kylin/api/cubes?cubeName=test_kylin_cube_with_slr&limit=15&offset=0
 	Authorization:Basic xxxxJD124xxxGFxxxSDF
 	Content-Type: application/json;charset=UTF-8 
```
### 3.	Then submit a build job of the cube. 
* 	PUT http://yourhost/kylin/api/cubes/{cube_name}/rebuild. For put request body detail please refer to [service doc](https://github.com/KylinOLAP/Kylin/wiki/Restful-Service-Doc). 
*   StartTime and endTime should be utc timestamp.
* 	This method will return a newly created job instance, in which the uuid is the identity of job to track job status.

### 4.	Track job status. 
* 	GET http://yourhost/kylin/api/jobs/1421ea52-d15e-480c-9983-e0549e386bf6
* 	job_status represents current status of job.

### 5.	If the job failed, you can resume the job. 
* 	PUT http://yourhost/kylin/api/jobs/1421ea52-d15e-480c-9983-e0549e386bf6/resume
