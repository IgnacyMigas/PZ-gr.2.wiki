# USER API

### v1/users
#### POST
```
Create new user.
Request parameters

Body:

{
   "username":"<username>",
   "password":"<password>"
}

Response

Success: 201 Failure: 400
```
### v1/login
#### POST
```
Returns JWT authentication token and refresh token in login process.
Request parameters

Body:

{
   "username":"<username>",
   "password":"<password>"
}

Response

Success: 200

{
   "access_token":"<access_token>",
   "refresh_token":"<refresh_token>"
}

Failure: 400, 401
```
### v1/token
#### POST
```
Returns new JWT access-token in token refresh process.
Token refresh:

Body:

{
   "refresh_token":"<refresh_token>"
}

Response

Success: 200

{
   "access_token":"<access_token>"
}

Failure: 400, 401, 422
```
#### DELETE
```
Invalidates refresh token.

Body:

{
   "refresh_token":"<refresh_token>"
}

Success: 200 Failure: 400, 401, 422
```

### v1/protected
#### GET
```
For testing purpose, returns current user name only when valid access-token
Token refresh:

Body:

{
   "access_token":"<access_token>"
}

Response

Success: 200 Failure: 401, 422

{ 
   "logged_in_as": "<username>"
}
```

***

# DATA API (API Gateway)
## v1/metrics
### GET
Returns an object containing a list of all metrics in the system.
#### Parameters
Header:
```
{
   "access-token":"<access-token>"
}
```
URL:

|  Name   |Required|  Type |   Description                                                                        |Default value|
|---------|--------|-------|--------------------------------------------------------------------------------------|-------------|
|name_like|optional| String|Narrows down the list to contain only metrics of name containing string               |             |
|  type   |optional| Array |Narrows down the list to contain only metrics of given type(s)                        |             |
|recursive|optional|Boolean|Yields all information for each individual metrics (host, type etc)                   |    false    |
|  meta   |optional| String|Adds to response ('true') or only yields ('only') description of metrics in the system|   'false'   |

#### Response
Success: 200
```
{
   "metrics":[
                {
                   "metric-id": "<id of metric>",
                   "monitor-id": "<unique name of monitor>"
                }
             ],
   "meta":{
      "types":[]
   }
}
```

If meta='only':
```
{
   "meta":{
      "types":[]
   }
}
```

Failure: 400, 401

### POST
Creates a new compound metric in a monitor containing a simple metric(s) on which the compound metric is based on. 
#### Parameters
Header:
```
{
   "access-token":"<access-token>"
}
```

Body: 
```
{  
   "kind":"<kind of compound metric>",
   "metric-ids":[<list of metrics' ids on which new metric is based>],
   "monitor-id": "<unique name of monitor>",
   "type":"<type of measurement, as in primitives>"
}
```

Currently supported kinds:

|   Name   |Arity|   Description                                      |     Additional parameters      |
|----------|-----|----------------------------------------------------|--------------------------------|
|moving-avg|  1  |Moving average over the part T time of measurements.| time (in seconds, default: 300)|


#### Response
Success: 201 
```
{
   "metric-id":"<id of metric>",
   "monitor-id": "<unique name of monitor>"
}
```

Failure: 400, 401

## v1/metrics/:id
### GET
Returns metric's info.
#### Parameters
Header:
```
{
   "access-token":"<access-token>"
}
```
URL:

|   Name   |Required|     Description                                                        |Default value|
|----------|--------|------------------------------------------------------------------------|-------------|
|monitor-id|optional|Optimized API gateway-Monitor communication if Monitor's id is as stated|             |

#### Response
Success: 200 
```
{
   "type":"<type of metric>",
   "id":"<id>",
   "unit":"<units of measurement>",
   "host-id":"<host-id>",
   "user-id":"<user-id>",
   "monitor-id":"<unique name of monitor>"
}
```

Failure: 401

### DELETE
Deletes the metric(only compound metrics). Metric can only be removed by the creator.
#### Parameters
Header:
```
{
   "access-token":"<access-token>"
}
```

#### Response
Success: 200

Failure: 401

## v1/metrics/:id/measurements
### GET
Returns [n] latest measurements for the metric.
#### Parameters
Header:
```
{
   "access-token":"<access-token>"
}
```
URL:

|   Name   |Required|   Type  |   Description                                                                                           |Default value|
|----------|--------|---------|---------------------------------------------------------------------------------------------------------|-------------|
|      n   |optional| Integer |Limits number of returned measurements to [n]                                                            |      n      |
|   from   |optional|Timestamp|Returns [n] measurements since specified date. If from and to specified whole interval is returned       |             |
|     to   |optional|Timestamp|Returns [n] latest measurements until specified date. If from and to specified whole interval is returned|             |
|    all   |optional| Boolean |Returns all measurements                                                                                 |    false    |
|monitor-id|optional|  String |Optimized API gateway-Monitor communication if Monitor's id is as stated                                 |             |

#### Response
Success: 200
```
[
   {
      "val":"<measurement value>",
      "ts":"<timestamp>"
   }
]
```
Failure: 400, 401

## v1/hosts
### GET
Returns a list of all hosts in the system.
#### Parameters
Header:
```
{
   "access-token":"<access-token>"
}
```
URL:

|    Name    |Required|  Type |   Description                                                                                                             |Default value|
|------------|--------|-------|---------------------------------------------------------------------------------------------------------------------------|-------------|
|    name    |optional| String|Returns hosts matching exact name.                                                                                         |             |
| name_like  |optional| String|Returns hosts with name containing given phrase.                                                                           |             |
|    top     |optional|Integer|Returns [n] top hosts for specified metric. [n] is value of top parameter, requires metric_types parameter to be specified.|             |
|metric_types|optional| Array |Specifies what types of metric the host must have measured. Must be present for top operation.                             |             |
| recursive  |optional|Boolean|Yields all information for each individual host (metrics etc)                                                              |    false    |


#### Response
Success: 200
```
[
   {
      "host-id":"<host id>",
      "monitor-id": "<unique name of monitor>"
   }
]
```

Failure: 400, 401


## v1/hosts/:id
### GET
Returns host info.
#### Parameters
Header:
```
{
   "access-token":"<access-token>"
}
```
URL:

|   Name   |Required| Type |   Description                                                          |Default value|
|----------|--------|------|------------------------------------------------------------------------|-------------|
|monitor-id|optional|String|Optimized API gateway-Monitor communication if Monitor's id is as stated|             |

#### Response
Success: 200
```
[
   {
      "host-id":"<host id>",
      "metrics": [
                    {
                        "type":"<type of metric>",
                        "metric-id":"<metric-id>",
                        "unit":"<units of measurement>",
                        "host-id":"<host-id>",
                        "user-id":"<user-id>",
                        "monitor-id":"<unique name of monitor>"
                    }
                 ]
   }
]
```
Failure: 401


## v1/monitors
### POST
(FOR INTERNAL USE) Registers a new instance of a monitor in API Gateway.
#### Parameters
Header:
```
{
   "access-token":"<access-token>"
}
```

Body: 
```
{  
   "monitor-id":"<unique name of the monitor>",
   "api-endpoint":"<address of monitor's API endpoint>"
}
```
#### Response
Success: 201

Failure: 400, 401, 409

### DELETE
(FOR INTERNAL USE) Removes an instance of a monitor from list of active monitors registered in the gateway.
#### Parameters
Header:
```
{
   "access-token":"<access-token>"
}
```

Body: 
```
{  
   "monitor-id":"<unique name of the monitor>"
}
```
#### Response:
Success: 200

Failure: 400, 401
***

# DATA API (Monitor)
## v1/metrics
### GET
Returns a list of all metrics aggregated by the monitor.
#### Parameters
as for [API Gateway](API#v1metrics)

#### Response
Success: 200
```
{
   "metrics":[
                {
                   "metric-id": "<id of metric>",
                   "monitor-id":"<unique name of the monitor>"
                }
             ],
   "meta":{
      "types":[]
   }
}
```
Failure: 400, 401

### POST
Creates a compound metric.
#### Parameters
as for [API Gateway](API#parameters-1)

#### Response
Success: 201 
```
{
   "metric-id":"<id of metric>",
   "monitor-id":"<unique name of the monitor>"
}
```
Failure: 400, 401

## v1/metrics/:id
### GET
Returns metrics info.
#### Parameters
Header:
```
{
   "access-token":"<access-token>"
}
```
#### Response
Success: 200 
```
{
   "type":"<type of metric>",
   "metric-id":"<metric-id>",
   "unit":"<units of measurement>",
   "host-id":"<host-id>",
   "user-id":"<user-id>",
   "monitor-id":"<unique name of monitor>"
}
```
Failure: 401

### DELETE
Removes a metric(applies only to compound metrics). Metric can only be removed by the creator.
#### Parameters
Header:
```
{
   "access-token":"<access-token>"
}
```

#### Response
Success: 200

Failure: 401

## v1/metrics/:id/measurements
### GET
Returns a list of [n] latest measurements.
#### Parameters
Header:
```
{
   "access-token":"<access-token>"
}
```
URL:

|Name|Required|Description|Default value|
|----|--------|-----------|-------------|
|   n|optional|Limits number of returned measurements to [n]|n| 
|from|optional|Returns [n] measurements since specified date. If from and to specified whole interval is returned||
|  to|optional|Returns [n] latest measurements until specified date. If from and to specified whole interval is returned||
| all|optional|Returns all measurements| false| 
#### Response
Success: 200
```
[
   {
      "val":"<measurement value>",
      "ts":"<timestamp>"
   }
]
```
Failure: 400, 401

### POST
(FOR INTERNAL USE) Adds new measurements.
Header:
```
{
   "access-token":"<access-token>"
}
```
Body:
```
[
   {
      "val":"<measurement value>",
      "ts":"<timestamp>"
   }
]
```
#### Response
Success: 201

Failure: 400, 401

## v1/hosts
### GET
Returns a list of all host being monitored by the monitor.
#### Parameters
as for [API Gateway](API#parameters-5)

#### Response
Success: 200
```
[
   {
      "host-id":"<host id>",
      "monitor-id": "<unique name of monitor>"
   }
]
```

Failure: 400, 401

### POST
(FOR INTERNAL USE) Registers a new host in the monitor. Also, registers metrics being collected at the host.
#### Parameters
Header:
```
{
   "access-token":"<access-token>"
}
```

Body: 
```
{  
   "host-id":"<unique name of the host>",
   "os":"<operating system>"
   "metrics": [
                 {
                      "type":"<metric type>",
                      "unit":"<measurement unit>",
                      "metric-id":"<unique name of the metric>"
                 }  
              ]
}
```
#### Response
Success: 201

Failure: 400, 401, 409

## v1/hosts/:id
### GET
Returns host info.
#### Parameters
Header:
```
{
   "access-token":"<access-token>"
}
```
#### Response
Success: 200
```
[
   {
      "host-id":"<host id>",
      "os":"<operating system>"
      "metrics": [
                    {
                       "type":"<type of metric>",
                       "metric-id":"<metric-id>",
                       "unit":"<units of measurement>",
                       "host-id":"<host-id>",
                       "user-id":"<user-id>",
                       "monitor-id":"<unique name of monitor>"
                     }
                 ]
     
   }
]
```
Failure: 401

