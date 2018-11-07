I've implemented 3 mechanisms to mininise downtime

1. **Error handling in the api code**<br>
This is quite straightforward and should be easily readable. The two main issues I've anticipated are
* malformatted data on either incoming request or database responses
* errors with the database connection

2. **Automatic restarting of any failures.** <br>
In the current setup this is achieved using Dockers in-built offering.<br> 
`  restart: 'unless-stopped'` <br>
I've applied this to every container defined in _docker-compose.yaml. This will automatically restart any container that exits unexpectedly.

Failures 1 & 2 can be demonstrated by kill the database container using the command below while sending GET or PUT requests
`sudo pkill -u 999 mysqld`
The API will notice the connection go down but will remain active issuing an appropriate response json

`{"message": "Hello, patrick! Your birthday is in 181 days"}`<br>
`{"message": "Hello, patrick! Your birthday is in 181 days"}`<br>
`michael@mmoyles-workstation-1:~/workspace/projectR$ sudo pkill -u 999 mysqld`<br> 
`projectr_database-container_1_2aae54302dbc exited with code 0`<br>
`{"message": "Error Reading from Database"}`<br>
`{"message": "Error Reading from Database"}`<br>


3. **Load Balancing**<br>
This has been achieved by launching 3 instances of the API, each in distinct containers, listening on separate host ports (configured in _docker-compose.yaml_) and forwarded to the same local container port to prevent the need for any unique configs in the api code. Another container is launched running an instance of _Nginx_ that listens on the default port, 5000, and forwards the requests to one of the 3 containers. This takes advantage of dockers container-hostname resolution, meaning the load-balancer.conf can reference the container names and container port instead of a their host and host port.

`  upstream hello {`<br>
    `server api-1-service:5000 max_fails=5 fail_timeout=30s;`<br>
    `server api-2-service:5000 max_fails=5 fail_timeout=30s;`<br>
    `server api-3-service:5000 max_fails=5 fail_timeout=30s;`<br>
  `}`<br>

In the event of one of the api containers going down, the load balancer is configured to remove it from the round robin after 5 failures in 30s (this should be enough time for docker to restart the container should it detect a failure)

Areas to improve
1. Single point of failure in the outwards facing load balancer.
2. An alerting framework to produce a notification if any of the containers fail and cannot be restarted.