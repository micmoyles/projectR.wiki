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


3. **Load Balancing**

Current weaknesses
1. Single point of failure in the outwards facing load balancer