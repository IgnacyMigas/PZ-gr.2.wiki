# USER API

## v1/users
### POST
Create new user.
#### Request parameters
`Body:
{
   "username":"<username>",
   "password":"<password>"
}`
#### Response
Success: 201
Failure: 400


## v1/token
### POST
Returns JWT authentication token and refresh token in login process or new JWT token in token refresh process.
#### Request parameters
##### Login:
`Body:
{
   "username":"<username>",
   "password":"<password>"
}`
##### Token refresh:
`Body:
{
   "refresh-token":"<refresh-token>"
}
`
#### Response
##### Login:
Success: 200
`{
   "access-token":"<access-token>",
   "refresh-token":"<refresh-token>"
}`

Failure: 400, 401
##### Token refresh:
Success: 200
`{
   "access-token":"<access-token>"
}`

Failure: 400, 401

### DELETE
Invalidates refresh token.

`Body:
{
   "refresh-token":"<refresh-token>"
}
`

Success: 200
Failure: 400
***

# DATA API (API Gateway)
## v1/metrics
### GET
Returns a list of all metrics in the system.
### POST
Creates a new compound metric in a monitor containing a simple metric(s) on which the compound metric is based on. 
## v1/metrics/:id
### GET
Returns metric's info.
### DELETE
Deletes the metric(only compound metrics). Metric can only be removed by the creator.
## v1/metrics/:id/measurements
### GET
Returns [n] latest measurements for the metric.
## v1/hosts
### GET
Returns a list of all hosts in the system.
## v1/hosts/:id
### GET
Returns host info.
## v1/monitors
### POST
(FOR INTERNAL USE) Registers a new instance of a monitor in API Gateway.
### DELETE
(FOR INTERNAL USE) Removes an instance of a monitor from list of active monitors registered in the gateway.
***

# DATA API (Monitor)
## v1/metrics
### GET
Returns a list of all metrics aggregated by the monitor.
### POST
Creates a compound metric.
## v1/metrics/:id
### GET
Returns metrics info.
### DELETE
Removes a metric(applies only to compound metrics). Metric can only be removed by the creator.
## v1/metrics/:id/measurements
### GET
Returns a list of [n] latest measurements.
### POST
(FOR INTERNAL USE) Adds new measurements.
## v1/hosts
### GET
Returns a list of all host being monitored by the monitor.
### POST
(FOR INTERNAL USE) Registers a new host in the monitor. Also, registers metrics being collected at the host.
## v1/hosts/:id
### GET
Returns host info.