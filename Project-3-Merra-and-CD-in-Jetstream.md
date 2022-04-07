## Project 3 CD on Jetstream and NASA MERRA data Exploration

## Design Plan

![project-3-architecture-png](https://user-images.githubusercontent.com/96559018/162098883-4c367ca2-7ef8-49ec-bd95-87969965f024.png)

## Architecture

- The REST based communication between the services from project 2 is replaced with Kafka based message streaming.


## Continuous Integration / Continuous Deployment

![project-3-ci-cd-pipeline](https://user-images.githubusercontent.com/96559018/162099242-5d2c3790-b086-4762-97dd-3afb9e1cc17e.png)

- Github Actions were used for Continuous integration and deployment.
- On pushing the code to Github the Github workflow is triggered to build and push the image to registry and simultaneously a rolling update is made on the Kubernetes cluster in the remote server.

### Branch setup for the pipeline

![project-3-branch-pipeline](https://user-images.githubusercontent.com/96559018/162100336-09933416-4cd9-4a7f-8e03-8ac0dfb6afb1.png)

- Each service has a feature and a development branch.
- The initial development for the service is done in the feature branch and on completion it is pushed to the develop branch
- A push to the develop branch triggers a workflow where the Github actions are implemented to build, create image and push the image to docker registry.
- The individual service development branches are merged to the develop branch and from there on push to the main branch an ssh connection is made to the remote server where the Kubernetes cluster is hosted and a rolling update is made.
- All the credentials and sensitive data are stored in the Github secrets.


