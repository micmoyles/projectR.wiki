## Run App

This application can be deployed as a standalone python/flaskRESTful app or within containers

To run as a standalone app <br>
`python api/src/api.py`<br>
This will require you to have a MySQL database configured with the appropriate tables and available to the app with credentials defined in `settings.yaml`<br>

`database:`<br>
    `host: da.ta.ba.se`<br>
    `port: 3306`<br>
    `user: username`<br>
    `password: p@ssw0rd`<br>

Recommended deployment is within the docker setup defined in docker-compose.yaml which addresses some of the points raised in the exercise. This will launch 5 containers
* 3 API front end handling http requests (python/flask/flaskRESTful)
* 1 Database (MySQL) which will be configured with the appropriate database, table and some initial entries (setup.sql)
* 1 Load Balancer (Nginx)

To build and launch this on a linux system, execute the following two commands
* docker-compose build
* docker-compose up

## Interact with App

Here are simple examples of curl GET and PUT requests.
1. Insert user with DOB not today<br>
`michael@mmoyles-workstation-1:~$ curl -X PUT http://localhost:5000/hello/patrick -d '{"dateOfBirth":"1988-05-07"}' --header "Content-Type: application/json"`<br>
`204`<br>
2. Check user<br>
`michael@mmoyles-workstation-1:~$ curl http://localhost:5000/hello/patrick`<br>
`{"message": "Hello, patrick! Your birthday is in 181 days"}`<br>
3. Update same user and apply dob = today<br>
`michael@mmoyles-workstation-1:~$ curl -X PUT http://localhost:5000/hello/patrick -d '{"dateOfBirth":"1990-11-07"}' --header "Content-Type: application/json"`<br>
`204`<br>
4. Check user<br>
`michael@mmoyles-workstation-1:~$ curl http://localhost:5000/hello/patrick`<br>
`{"message": "Hello, patrick! Happy Birthday!"}`<br>




