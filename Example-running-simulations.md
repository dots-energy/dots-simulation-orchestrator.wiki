# Running a simulation
To understand the concepts of DOTs and get started with designing co-simulation, an example of defining a simple simulation is given.

## 1. ESDL file
The first step of designing a co-simulation with DOTs is building an esdl file. The esdl file defines your whole energy system scenario. From network topology, to weather forecasts, to demand profiles. An esdl file can be created with the [ESDL map editor](https://www.esdl.nl/adviseurs.html#image1-1m) or using the [python package](https://pypi.org/project/pyESDL/) that is offered by the esdl developers. 

Now lets consider an esdl file that has the following energy system in it (in reality an esdl file is :

```                                 
                                     Import             WeatherService
                                       |
                                       |
                                   Transformer
                                       |
                                       |
           ElectricityCable -------- Joint ----------ElectricityCable
               |                                         |
               |                                         |
PVPanel -- EConnection -- PVPanel         PVPanel -- EConnection

```
First, the energy system that is defined has two connections to the electricity grid (Indicated by EConnection). The two connections are connected to two and one pv panel respectively. Furthermore both connections are connected to a transformer via an electricity cable indicated by the Electricity cable type. The joint represents the connection point both cables have to the transformer. Then the object connected to the top of the transformer is an import object. This can be seen as a node that provides a source for the electricity grid. In a powerflow calculation scenario the econnections can be considered as loads, the electricity cables as lines, the joint object as nodes and the import objects as source. Finally, there is a weatherservice defined this is a time series profile for the weather data.