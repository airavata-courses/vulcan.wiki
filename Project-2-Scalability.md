## Project 2 – Scalability

## Design Plan

<img width="1167" alt="image" src="https://user-images.githubusercontent.com/96559018/156868986-0741bfc0-d23d-4d7a-9a93-a13be8de1ce5.png">

## Kubernetes

- Minikube cluster is used to deploy scale each of the microservices. The application was tested for various amounts of load with Apache Jmeter. 

## Pre-requisites

- Minikube cluster with kubectl installed and configured to use your cluster
- Docker cli installed, you must be signed into your Docker Hub account

## Setup

- Navigate to this [folder](https://github.com/airavata-courses/vulcan) and run the following command deploy the application in the Kubernetes cluster

                kubectl apply -f kubernetes/. --recursive

- To manually scale the application to 3 replicas run the following [kube-scale](https://github.com/airavata-courses/vulcan/blob/main/kube-scale.sh) script file with -r as 3

                bash kube-scale.sh -r 3

---
## Jmeter 

[Jmeter Test details and Report](https://github.com/airavata-courses/vulcan/tree/develop/Jmeter)
