## Google Cloud

![](https://raw.githubusercontent.com/micmoyles/projectR/master/systemDiagram.jpg)

In the above diagram, I am illustrating only two separate instances of the service being deployed but the concept scales horizontally.

In addressing a single point of failure from my submission, the Nginx load balancer has been replaced with the Google Cloud Load Balancer. This is a GCP managed service which will automatically be replaced should it fail. This outward facing load balancer forwards traffic to regional load balancers which distribute traffic across the instances of the API.

I have used the Google Cloud SQL in place of a self maintained MySQL database running in a Docker container. Doing so allows us take advantage of the Cloud SQL replication. I have placed one instance of the database in each site and will have each API read and write from its local database.

Should traffic in any one region increase beyond a configurable limit. We can use the Autoscaling feature to automatically deploy new compute nodes running the API service.