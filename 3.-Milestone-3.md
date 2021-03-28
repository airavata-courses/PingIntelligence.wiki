TASKS:
* Dockerized all Microservices
* Established CI/CD pipeline using Jenkins
* Deployed containerized microservices using Kubernetes
* Automation Scripts for management of VMs and Deployment of Kubernetes
* Deployed entire system on vanilla Jetstream VMs

----------------------------------------------------------------------------------------

Our first step was to create dockerized versions of each micro-service. After that, we integrated all microservices to be continuously deployed using Jenkins Thus, Jenkins provided continuous deployment by pushing every new git commit into docker hub ( docker registry) Continuous deployment was achieved via ssh-ing into our kubectl pod through the Jenkins pipeline. Each new build inside the docker hub deploys the image into the Kubernetes cluster.

----------------------------------------------------------------------------------------

![](https://github.com/airavata-courses/PingIntelligence/blob/main/Design_Documents/Milestone3.png)

----------------------------------------------------------------------------------------

Flow
* Push commit on Github repo on specific microservice branch
* This will trigger a Jenkins build for a new docker image
* Jenkins will also check on the test cases written for that image before pushing image on Docker Hub
* Once new image is created, Jenkins will SSH to Kubernetes Server and deploy the new microservice image. This will also remove previous version of that microservice

Website Deployed at: http://149.165.156.145:30030/

------------------------------------------------------