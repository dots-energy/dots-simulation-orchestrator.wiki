# DOTS - Energy System Simulation framework

## Introduction
DOTS (original name: Distributed Orchestrated Time Simulation) was created with the purpose of modeling energy systems consisting of several different energy components (production, consumption, conversion, storage, transport) described using [ESDL](https://energytransition.gitbook.io/esdl/). Developing code that simulates many different components can result in a large, complex and difficult to maintain codebase. A microservices approach can tackle this issue, as well as add flexibility to reuse components in other projects. This micro services approach also allows for horizontal scaling of time consuming calculations. However, setting up a microservice architecture can be a hurdle for some contributors to the code. DOTS has been created with the aim of allowing scientists to focus on implementing logic and physics while developing self-contained scalable calculation services for specific components.

## Description
A simulation framework to model energy systems described in [ESDL](https://energytransition.gitbook.io/esdl/). It allows for independent development of scalable calculation services for specific energy objects or services (e.g. PV panel, battery, EV, weather prediction, DSO). The simulations are run on a (cloud) cluster, the results are stored in an [influxdb](https://www.influxdata.com/) database which can be analyzed and viewed online using [grafana](https://grafana.com/), see the component diagram below.  
![dots component diagram](https://github.com/dots-energy/simulation-orchestrator/blob/main/docs/dots_go-e_component_diagram.png)

### Repositories
The following repositories are used:
- [Simulation Orchestrator](https://github.com/dots-energy/simulation-orchestrator): Start and manage simulations via a REST API (_[FastAPI](https://fastapi.tiangolo.com/)_, _[pyESDL](https://pypi.org/project/pyESDL/)_)
- [Model Services Orchestrator](https://github.com/dots-energy/model-services-orchestrator): Deploy and manage calculation service models on Kubernetes (_[python asyncio-mqtt](https://pypi.org/project/asyncio-mqtt/)_, _[kubernetes python client](https://pypi.org/project/kubernetes/)_)
- [Calculation Service Generator](https://github.com/dots-energy/calculation-service-generator): Create calculation service boilerplate code from a configuration yaml file (_[Cookiecutter](https://cookiecutter.readthedocs.io/en/stable/)_, _[Jinja2](https://jinja.palletsprojects.com/en/3.1.x/)_)
- **Calculation service repositories**: Calculation service repositories for different energy components (from 'Calculation Service Generator' template). 

Each repository contains a README with more information.

### Terminology
- **calculation service**: a code repository containing calculation logic aimed at a specific energy (ESDL) object, for instance a PV installation, battery or heat pump. Alternatively there are general services, for instance a weather service or aggregator.
- **calculation service configuration file**: yaml file used by the Calculation Service Generator. This contains the exact format of the input and output data, per calculation in the service.
- **calculation model**: a running instance of a calculation service, created from a docker image in the service repository. Multiple models can exist for a single service, set in the calculation service definition.
- **calculation service definition**: describes which calculation service is used with which ESDL object type. And the calculation service docker image url (on dockerhub) and number of models (each model runs in a separate container).

### Calculation flow
What happens when a simulation is started is described in a detailed [sequence diagram](Detailed-sequence-diagram).

## Installation
To run a simulation a number of components needs to be up and running on Kubernetes. Secondly, docker images of the calculation services need to be available.

### Required running components
- **Simulation Orchestrator**
- **Model Services Orchestrator**
- **Mosquitto**: message broker
- **InfluxDB**: database
- **Grafana**: analytics and visualization (optional)

### Deploy on Azure Kubernetes Service
For the GO-e project all components are deployed on [AKS](https://learn.microsoft.com/en-us/azure/aks/). On Azure use [deploy_dots.sh](https://github.com/dots-energy/simulation-orchestrator/blob/main/k8s/deploy_dots.sh) to deploy DOTS:
```bash
./deploy_dots.sh -u <user_name> -p <password>
```
The supplied <user_name> and <password> will be used for InfluxDB and Grafana.
This script will do the following:
- setup a cluster (on Azure or Kind) with dots namespace
- grep the kubernetes api token and put it in a k8s secret for the MSO
- deploy k8s env vars and secrets containing mosquitto, influxdb and grafana passwords
(the default password values in env-secret-config_template.yaml should be updated for Azure)
- deploy grafana, influxdb, mosquitto, MSO and SO

For the MSO and SO the 'imagePullPolicy' is set to 'Always'. Furthermore, a password for the api user account `DotsUser` is generated and put in the Simulation Orchestrator container's environment variable.

### Deploy on local cluster
Alternatively a local cluster could be used for testing, for instance [kind](https://kind.sigs.k8s.io/). With kind and [kubectl](https://kubernetes.io/docs/tasks/tools/) installed run [deploy_dots.sh](https://github.com/dots-energy/simulation-orchestrator/blob/main/k8s/deploy_dots.sh) but with the `-k` flag. This will result in the same steps as above but will start by creating a cluster. For more information, and a test POST body for a test simulation, see the [Simulation Orchestrator README](https://github.com/dots-energy/simulation-orchestrator/tree/main#readme).

## Create Calculation Services
A calculation service boilerplate project can be created using the calculation service generator using a yaml configuration file.

### Configuration file
The calculation service generator configuration file contains should contain the name of the service and the name and data types of IO data, see example below.
It is important to take care that the input data originating from another service matches the output data of the origin service exactly.
```yaml
---
# 'Calculation Service Generator' Service description
#
# for all 'key: value' pairs: no spaces, no capitals (snake_case)
# all values can (should) be changed by the user
# key names can be changed as well, except when indicated as 'IMMUTABLE'
#
# 'variables' sections (calculations input/output data) consist of 1 or more items: 'variable_name: variable_type'
# supported variable types are:  'int', 'float', 'str', 'bool', 'dict',
#                                'List[int]', 'List[str]', 'List[bool]', 'List[float]', 'List[List[float]]'
#
# The 'calculations' input data names ('receives') may contain duplicates (multiple calculation can use the same data)
# The 'calculations' output data names ('sends') should not contain duplicates
# When data is sent from one service to another, it is important the data name and structure
#   (list of 'variable_name: variable_type') are the same

default_context: # 'default_context'-key IMMUTABLE
    service_name: service_name # 'service_name'-key IMMUTABLE
    version: 1.0.0 # 'version'-key IMMUTABLE
    calculations: # 'calculations'-key IMMUTABLE
        calc1:
            receives: # 'receives'-key IMMUTABLE
                origin_service1:
                    input_data1:
                        input1_var1: bool
                        input1_var2: List[List[float]]
                    input_data2:
                        input2_var1: dict
                        input2_var2: bool
                        input2_var3: float
            sends: # 'sends'-key IMMUTABLE
                output_data1:
                    output1_var1: float
        calc2:
            receives: # 'receives'-key IMMUTABLE
                origin_service1:
                    input_data1:
                        input1_var1: bool
                        input1_var2: List[List[float]]
                origin_service2:
                    input_data3:
                        input3_var1: float
            sends: # 'sends'-key IMMUTABLE
                output_data2:
                    output2_var1: List[str]
                    output2_var2: float
                output_data3:
                    output3_var1: dict
```

### Create boilerplate service
Run the following command (replace `<absolute path to the configuration yaml>` and `<absolute path to the output directory>` appropriately):  
**Prerequisite**: [docker](https://docs.docker.com/get-docker/) needs to be installed and running
```bash
docker run --rm -v "<absolute path to the configuration yaml>:/usr/src/app/input/config.yaml" -v "<absolute path to the output directory>:/usr/src/app/output" dotsenergyframework/calculation-service-generator:0.0.6
```
This creates a folder containing the boilerplate project which:
- Can be deployed on Kubernetes
- Parses ESDL to get attribute values and connected ESDL objects
- Contains I/O data classes with protobuf parsing
- Sends/receives lifecycle and data MQTT messages
- Starts calculations when all expected data has been received and sends output
- Writes to InfluxDB
- Closes down when simulation is done or terminated
- Local testing setup

### Implement calculation logic
In 'model/calculation/service_calc.py' there is a function per calculation which receives and sends ‘model/io/io_data.py’ data objects (as in service configuration). Logic needs to be implemented in these function, which can obviously refer to other files and libraries.

### Local testing
Local testing is setup:
1. ‘start_local_infrastructure.sh’: mosquitto, influxdb, grafana
2. `start_test_simulation.py’: mock simulation orchestrator and required input data which:
    - creates test ESDL file
    - waits for ‘ReadyForProcessing’ from calculation service, sends ‘ModelParameters’ containing the ESDL file
    - sends ‘NewStep’ messages and required input data
3. run ‘main.py’ or ‘test/run_service_in_container.sh’: start the service model
   alternatively you can run ‘main.py’ directly. For this to work make sure you have installed the dependencies in requirements.txt, probably in a virtual environment.

Now the simulation should run and logs and database results can be inspected.

### Push docker image
When the calculation service is done build and push the image to be used by cloud simulator:
```bash
deploy/build_and_push_image_ci_tno_dots_go-e.sh
```
## Authentication
In order to make use of the api, an authentication token is required, this token can be obtained by sending a post request to the token endpoint. The username and the password should be send as form-urlencoded parameters.

![Openapi authenticate](https://github.com/dots-energy/simulation-orchestrator/blob/main/docs/images/Authentication-token.png)

The token in the response can then be used to authenticate with the other endpoints. The username is "DotsUser" and the password can be found with OpenLens. If you click the so-rest container and scroll to the environment section you will find the password by clicking the eye icon of the OAUTH_PASSWORD property. 
![Openapi authenticate](https://github.com/dots-energy/simulation-orchestrator/blob/main/docs/images/lens-pwd.png)

## Usage: run a simulation
Go to the OpenAPI of the Simulation Orchestrator which is running on: `<SO AKS IP>:8001/docs` (&lt;SO AKS IP&gt; is the Simulation Orchestrator Azure IP address), or for local kind cluster: `localhost:8011/docs`. 
First authorize yourself with button in the top right corner. The username is `DotsUser` and the password can be found in the Simulation Orchestrator container's secrets using OpenLens.
Use the POST request, see below, with an base64 encoded (without padding) ESDL file.  
![openapi POST](https://github.com/dots-energy/simulation-orchestrator/blob/main/docs/images/openapi-post.png)  
Most of the parameters in the body are self explanatory. `keep_logs_hours` is the number of hours delay after completion of a simulation. After this delay the pods will be cleaned up and the logs will no longer be accessible. The `number_of_models` for each calculation service sets the number pods that will be started up for that service. If a service is calculation intensive this number could be increased to allow concurrent calculation for the ESDL objects that correspond to the service. A value of `0` will create a pod per ESDL object.
### View results
Access the InfluxDB database on `<SO AKS IP>:8086` or `localhost:8096` via [InfluxDB studio](https://github.com/CymaticLabs/InfluxDBStudio/releases) (go to Assets). Or import the database in Grafana which can be accessed on `<SO AKS IP>:3000` or `localhost:3010`. The default user and password for InfluxDB and Grafana are admin, admin. This should have been changed during cloud installation.  
[OpenLens](https://github.com/MuhammedKalkan/OpenLens), make sure to also install this [extension](https://github.com/alebcay/openlens-node-pod-menu#installing-this-extension), can be used to view the logs of the components running on the cluster, including the calculation service models. Connect to the cluster and go to: Workloads, Pods and select the 'dots' namespace, see the image below. The first 5 pods contain the required components described above. Below are the calculation service model pods, which will be cleaned up eventually.  
![Lens screenshot](https://github.com/dots-energy/simulation-orchestrator/blob/main/docs/images/lens-screen.png)  
### Check simulation progress or terminate simulation
After a simulation POST a `simulation_id` is returned, this can be used in a GET request to get the simulation status (progress) or in a DELETE request to terminate a simulation. Additionally a list of simulations can be retrieved.  
![openapi GET DELETE GET](https://github.com/dots-energy/simulation-orchestrator/blob/main/docs/images/openapi-get-delete-get.png)

## Usage queue a simulation
In addition to running a single simulation, it is also possible to queue multiple simulations by doing a post request to the queue endpoint:
![openapi queue simulation](https://github.com/dots-energy/simulation-orchestrator/blob/main/docs/images/openapi-queue-post.png)

This will put the simulation in a FIFO queue, if the queue is empty the simulation will start directly. Whenever the queue is non empty it will be appended to the queue and start when it is its turn.