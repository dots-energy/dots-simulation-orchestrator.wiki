# DOTS - Energy System Simulation framework

## Introduction
DOTS (original name: Distributed Orchestrated Time Simulation) was created with the purpose of modeling energy systems consisting of several different energy components (production, consumption, conversion, storage, transport) described using [ESDL](https://energytransition.gitbook.io/esdl/). Developing code that simulates many different components can result in a large, complex and difficult to maintain codebase. A microservices approach can tackle this issue, as well as add flexibility to reuse components in other projects. This micro services approach also allows for horizontal scaling of time consuming calculations. However, setting up a microservice architecture can be a hurdle for some contributors to the code. DOTS has been created with the aim of allowing scientists to focus on implementing logic and physics while developing self-contained scalable calculation services for specific components.

## Description
A simulation framework to model energy systems described in [ESDL](https://energytransition.gitbook.io/esdl/). It allows for independent development of calculation services for specific energy objects or services (e.g. PV panel, battery, EV, weather prediction, DSO). The simulations are run on a (cloud) cluster, the results are stored in an [influxdb](https://www.influxdata.com/) database which can be analyzed and viewed online using [grafana](https://grafana.com/), see the component diagram below.  
![dots component diagram](https://github.com/EES-TUe/dots-simulation-orchestrator/blob/main/docs/images/static/dots_go-e_component_diagram.png)

### Repositories
The following repositories are used:
- [Simulation Orchestrator](https://github.com/dots-energy/dots-simulation-orchestrator/): Start and manage simulations and calculation service models via a REST API (_[FastAPI](https://fastapi.tiangolo.com/)_, _[pyESDL](https://pypi.org/project/pyESDL/)_)
- [Dots Infrastructure](https://github.com/dots-energy/dots-infrastructure): python package that contains code to set up a calculation service and integrate into the Dots [helics federation](https://docs.helics.org/en/latest/user-guide/fundamental_topics/helics_terminology.html).
- [Calculation Service Template](https://github.com/dots-energy/Dots-calculation-service-template): Create calculation a calculation service by creating a new repository using this Github Template.
- [Calculation service repositories](https://github.com/dots-energy-services/): Calculation service repositories for different energy components (from 'Calculation Service' template). 

Each repository contains a README with more information.

### Terminology
- **calculation service**: a code repository containing calculation logic aimed at a specific energy (ESDL) object, for instance a PV installation, battery or heat pump. Alternatively there are general services, for instance a weather service or aggregator.
- **calculation model**: a running instance of a calculation service, created from a docker image in the service repository. Multiple models can exist for a single service, set in the calculation service definition.
- **calculation service definition**: describes which calculation service is used with which ESDL object type. And the calculation service docker image url (on dockerhub) and number of models (each model runs in a separate container).

### Calculation flow
What happens when a simulation is started is described in a detailed the sequence diagram below:
![dots sequence diagram](https://github.com/dots-energy/dots-simulation-orchestrator/blob/main/docs/images/static/dots_go-e_sequence_diagram.png)

## Installation
To run a simulation a number of components needs to be up and running on Kubernetes. Secondly, docker images of the calculation services need to be available.

### Required running components
- **Simulation Orchestrator**
- **InfluxDB**: database
- **Grafana**: analytics and visualization (optional)

### Deploy on Azure Kubernetes Service
All components can be deployed on [AKS](https://learn.microsoft.com/en-us/azure/aks/). On Azure use [deploy_dots.sh](https://github.com/dots-energy/dots-simulation-orchestrator/blob/main/k8s/deploy_dots.sh) to deploy DOTS:
```bash
./deploy_dots.sh -u <user_name> -p <password> -c <context>
```
The supplied <user_name> and <password> will be used for InfluxDB and Grafana. The supplied <context> is the name of the context in your kube config that is connected to an azure kubernetes cluster.
This script will do the following:
- setup a cluster (on Azure or Kind) with dots namespace
- grep the kubernetes api token and put it in a k8s secret for the SO
- deploy k8s env vars and secrets containing influxdb and grafana passwords
(the default password values in env-secret-config_template.yaml should be updated for Azure)
- deploy grafana, influxdb and SO

For the SO the 'imagePullPolicy' is set to 'Always'. Furthermore, a password for the api user account `DotsUser` is generated and put in the Simulation Orchestrator container's environment variable.

### Deploy on local cluster
Alternatively a local cluster could be used for testing, for instance [kind](https://kind.sigs.k8s.io/). With kind and [kubectl](https://kubernetes.io/docs/tasks/tools/) installed run [deploy_dots.sh](https://github.com/dots-energy/dots-simulation-orchestrator/blob/main/k8s/deploy_dots.sh) but with the `-k` flag. This will result in the same steps as above but will start by creating a cluster. For more information, and a test POST body for a test simulation, see the [Simulation Orchestrator README](https://github.com/dots-energy/dots-simulation-orchestrator?tab=readme-ov-file#simulation-orchestrator-for-the-energy-system-microservices-cloud-simulator). If you are deploying the cluster locally for the first time don't forget to add the execution permission to the `deploy_dots.sh` file i.e. run `chmod +x *.sh`.

## Create Calculation Services
A calculation service boilerplate project can be created using the (dots calculation service github template)[https://github.com/dots-energy/Dots-calculation-service-template]

### Implement calculation logic
The Github template comes with an example implementation of a calculation service called **EConnection** in the template found in `EConnection.py`. Further instructions can be found in the readme of the [calculation service github template's readme](https://github.com/dots-energy/Dots-calculation-service-template).

## Authentication
In order to make use of the api, an authentication token is required, this token can be obtained by sending a post request to the token endpoint. The username and the password should be send as form-urlencoded parameters.

![Openapi authenticate](https://github.com/dots-energy/dots-simulation-orchestrator/blob/main/docs/images/static/Authentication-token.png)

The token in the response can then be used to authenticate with the other endpoints. The username is "DotsUser" and the password can be found with OpenLens. If you click the so-rest container and scroll to the environment section you will find the password by clicking the eye icon of the OAUTH_PASSWORD property. 
![Openapi authenticate](https://github.com/dots-energy/dots-simulation-orchestrator/blob/main/docs/images/static/lens-pwd.png)

## Usage: run a simulation
Go to the OpenAPI of the Simulation Orchestrator which is running on: `<SO AKS IP>:8001/docs` (&lt;SO AKS IP&gt; is the Simulation Orchestrator Azure IP address), or for local kind cluster: `localhost:8011/docs`. 
First authorize yourself with button in the top right corner. The username is `DotsUser` and the password can be found in the Simulation Orchestrator container's secrets using OpenLens.
Use the POST request, see below, with an base64 encoded (without padding) ESDL file.  
![openapi POST](https://github.com/dots-energy/dots-simulation-orchestrator/blob/main/docs/images/static/openapi-start-post.png)  
Most of the parameters in the body are self explanatory. `keep_logs_hours` is the number of hours delay after completion of a simulation. After this delay the pods will be cleaned up and the logs will no longer be accessible. 

For the calculation service paramters, the `number_of_models` sets the number pods that will be started up for that service. If a service is calculation intensive this number could be increased to allow concurrent calculation for the ESDL objects that correspond to the service. A value of `0` will create a pod per ESDL object.
Furthermore, the `esdl_type` is the esdl type that a calculation service simulates. For example, if you have a calculation service that simulates a pv panel the corresponding esdl_type = `PVInstallation`. The `service_image_url` parameter is used to specify the image url the calculation service template publishes image to this organization's image registry. The default URL is: `ghcr.io/dots-energy/$IMAGE_NAME` where `$IMAGE_NAME` should be replaced by the name of the image. Finally, `amount_of_calculations` specifies the amount of calculations a calculation service has. It is important that this is set to the correct amount.

### View results
Access the InfluxDB database on `<SO AKS IP>:8086` or `localhost:8096` via [InfluxDB studio](https://github.com/CymaticLabs/InfluxDBStudio/releases) (go to Assets). Or import the database in Grafana which can be accessed on `<SO AKS IP>:3000` or `localhost:3010`. The default user and password for InfluxDB and Grafana are admin, admin. This should have been changed during cloud installation.  
[OpenLens](https://github.com/MuhammedKalkan/OpenLens), make sure to also install this [extension](https://github.com/alebcay/openlens-node-pod-menu#installing-this-extension), can be used to view the logs of the components running on the cluster, including the calculation service models. Connect to the cluster and go to: Workloads, Pods and select the 'dots' namespace, see the image below. The first 5 pods contain the required components described above. Below are the calculation service model pods, which will be cleaned up eventually.  
![Lens screenshot](https://github.com/dots-energy/dots-simulation-orchestrator/blob/main/docs/images/static/lens-screen.png)  
### Check simulation progress or terminate simulation
After a simulation POST a `simulation_id` is returned, this can be used in a GET request to get the simulation status (progress) or in a DELETE request to terminate a simulation. Additionally a list of simulations can be retrieved.  
![openapi GET DELETE GET](https://github.com/dots-energy/dots-simulation-orchestrator/blob/main/docs/images/static/openapi-get-delete-get.png)

## Usage: queue a simulation
In addition to running a single simulation, it is also possible to queue multiple simulations by doing a post request to the queue endpoint:
![openapi queue simulation](https://github.com/dots-energy/dots-simulation-orchestrator/blob/main/docs/images/static/openapi-queue-post.png)

This will put the simulation in a FIFO queue, if the queue is empty the simulation will start directly. Whenever the queue is non empty it will be appended to the queue and start when it is its turn.