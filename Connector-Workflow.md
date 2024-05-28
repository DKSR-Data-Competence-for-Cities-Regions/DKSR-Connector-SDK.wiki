The data processing chain of UrbanPulse consists of different entities which must be configured to provide data to applications and services. The SDK supports developers in creating connectors which can create the configurations of sensors, connectors, event types and statements automatically. 

![connector sdk workflow](https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102658834/36be5e7c-e2ef-49d4-9630-9d28ff73a74a)

### Sensor
An device or entity that has data to send is considered as a Sensor in the OUP context. It can be a single source of data like a single physical sensor sending temperature data, or just web API sending data from multiple data sources that it binds to. Each Sensor is assigned an unique ID which is automatically generated and registered on the platform.

### Connector
A connector represents a software component that converts the message of a sensor system into a homogeneous message format and identifies the data source [sensor]. A connector forwards the measured values individually or in bulk in JS0N format to the OUP event interface. Each Connector is assigned an unique ID which is automatically generated and registered on the platform.

### Event Type
Whenever a sensor creates and sends the data to the OUP through the Connector Component, it is called an event. Based on the type of data that each sensor creates like temperature, pressure -> the related tempeartre and pressure event types are created and registered on the OUP with their unique IDs.

### Statement
Based on the data sets created and stored from the events, a Statement can select, aggregate, register and trigger events. For example, from all the temperature events recorded, a statement can select, filter, aggregate and expose the events where temperature was found to be more than 40 °C. 

### Listener
A Listener is an entity that is needed to listen to the resulting events from statements. It can be an URI that is registered on the OUP which allows the events recorded to be accessed as a file.

### Data Consumer
It is the end application that consumes the output data from the OUP through the Listener entity. The URI that the Listener creates can be used in the end application to consume the required data. 
