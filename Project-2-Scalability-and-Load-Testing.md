## Goals

### Load testing

- Measure application behaviour and throughput by increasing the load with tools like Apache Jmeter
- Make plots of the metrics obtained and find ways to improve system's effeciency

  #### Load Test plan
  - Hardware resource usage estimation
  - Number of users
  - Expected throughout at each microservice
  - Estimated usage of resources

Scalability

- Understand the fault tolerance of the application
- Deploy the application with Kubernetes cluster in the Jetstream VM
- Determine the performance of the application by scaling with different replications.

## Design Plan

<img width="1167" alt="image" src="https://user-images.githubusercontent.com/96559018/156868986-0741bfc0-d23d-4d7a-9a93-a13be8de1ce5.png">

## Kubernetes

- Minikube cluster is used to deploy scale each of the microservices. The application was tested for various amounts of load with Apache Jmeter. 

## Pre-requisites

- Minikube cluster with kubectl installed and configured to use your cluster
- Docker cli installed, you must be signed into your Docker Hub account

## Setup

- Run the following command deploy the application in the kubernetes cluster

                kubectl apply -f kubernetes/. --recursive

- To manually scale the application to 3 replicas run the following script file with -r as 3

                sh kube-scale.sh -r 3

---
## Jmeter 

[Jmeter Test details and Report](https://github.com/airavata-courses/vulcan/blob/develop/Jmeter/Project2-Scalability.md)