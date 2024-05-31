## Install required Connector SDK dependencies  

Download the files provided into a folder locally from https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/wiki/Software-Components-Required

Command for installing the _install_dependencies.bat_ file (https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/blob/main/install_dependencies.bat) is provided in the main repository. Open command console and run the _.bat_ file. The provided dependencies would be installed in the local MAVEN repository.

## JAVA project Setup 
For this, users need to correctly set the MAVEN repository with the necessary Environment variables. Once the repository is available, create a new JAVA project in Intellij and include the POM files as provided.

After installing the dependency, create a maven project and add the below dependency to the project,

![image](https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102675978/d840d94b-08a2-4654-a679-dc8e45ec4b82)

After adding the dependency add plugins to create a fat jar with vertx launcher and main verticle.

![image](https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102675978/f0b7aa20-085f-45df-bd36-406adfb84702)

Vertx launcher and Main verticle configuation.

![image](https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102675978/4568f9dd-baf6-4ec0-bc70-c0e5cb335f24)

Sample project structure in the IDE,

![image](https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102675978/5c54d40d-0757-4acc-9f84-1d0d9fb45bc6)


## Add an inbound consumer

In this example the _de.urbanpulse.connector.sdk.inbound.HttpServerVerticle_ is used to start a http server which will get data pushed to it. Here an example configuration to the config.json:

<img width="709" alt="image" src="https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102658834/4fc4ee2f-2dd0-43a5-af57-35ad1a21160c">

* _host_ , _port_ , _method_ where the server should wait for what type of requests (GET, POST etc.). Default is GET localhost:8080
* _keepAlive_ is pointing at the TCP keep alive property. Default is false.
* _path_ describes the REST path where the verticle will wait for data. The default one is _/_.
* _credentials_ allow to define Basic Auth credentials that will be used to validate incoming requests.
* _encryption_ if support for https is needed, then provide a certificate and turn the encryption on. Fill in if needed, as by default the encryption is turned off.

A post example for this configuration will then look something like this:

<img width="859" alt="image" src="https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102658834/c8de537d-6219-43f7-8e6a-1b28d7c8b7b2">

At the end also add the verticle to the deploymentOrder. Just make sure it is being initialized at the end so that other verticles in the pipeline are up and running:

<img width="758" alt="image" src="https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102658834/bf2b6d76-63f1-49d1-b051-e7b8fd784805">

## Add PreProcessing

Inside the config.json add the following configuration for the PreProcessing verti

<img width="892" alt="image" src="https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102658834/9f046271-65cc-48b8-bb55-2139f82bc44c">

Now we need some of the existing Commands to process and check the incoming data. Let’s say we expect the incoming data to be in the format:

<img width="197" alt="image" src="https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102658834/1d4e4398-0f82-4b93-8dee-e2a695ab331b">

At first, define a custom Command to handle the different type properties:

<img width="757" alt="image" src="https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102658834/723d298d-77d9-4b57-ab54-fe20932f77e1">

This is just an example of how a custom Command could look like (the logic or structure is irrelevant). One thing to keep in mind is that the input can be of a different type, it does not necessarily have to be _io.vertx.core.buffer.Buffer_ . Also at the end the data out of the command needs to be sent out as a _List<io.vertx.core.json.JsonObject>_ .

In this example the data will then go to the next Command in the list the _FilterByMandatoryFieldsCommand_ . The Command then will make sure that each of the incoming events will have the properties id and value always present and they won’t be null. Same as with the _HttpServerVerticle_ is to be added to the _PreProcessorVerticle_ in the _deploymentOrder_ . Because the commands are not verticles there is necessity to add them.

## Add Processing

After the _PreProcessing_ is done the data will then be sent to the _DefaultProcessor_ , where it will receive a a timestamp:

<img width="872" alt="image" src="https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102658834/e7a7a7d3-17b8-4244-8098-88d53e108979">

Same thing with the _DefaultProcessingVerticle_ which needs to be added to the _deploymentOrder_ .

## The SDKConnectorVerticle

As describe in the _deploymentOrder_ chapter the _SDKConnectorVerticle_ contains multiple verticles used for connecting to OUP and managing entities of the Data Platform like the EventType(s), Sensors, Categories etc.

### The upManagement Object

Here specify the correct URL, _username_ and _password_ so that the connector can connect and authenticate with OUP.

### The Factories Objects

Here different factory classes can be found in the config. See the **Adding Factories** part in the document above for more info on the Factories.

## The CategoryFactory

Using this factory, one can group the Sensors of a _Connector_ inside a _Category_ . There already are implementations, but if necessary one can implement the _CategoryFactory_ interface and provide custom logic. A _categoryFactory_ must be provided but if no Category is needed, just use _CategoryFactoryDefaultImpl_ which won’t create and map _Sensors_ to a _Category_ .

One way to create a _Category_ is to use the _CategoryFactoryJsonImpl_ and provide a config like this:

<img width="827" alt="image" src="https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102658834/d33ca70f-eb17-4d6f-b415-262d9960f4cb">

This will create the _Category_ MyTestCategory and will add all of the incoming Sensors of this connector to it.

## The SensorFactory

This defines how the _Sensors_ should be created. Just like the _CategoryFactory_ one can provide a custom solution by implementing the interface _SensorFactory_ and configuring the connector to use it.

Below is the default implementation:

<img width="782" alt="image" src="https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102658834/0b41bc80-b870-4937-abea-fd36ac71be50">

## The SensorEventFactory

This factory is responsible for the definition of the _EventType_ (the schema of the events). There are to ways to provide the schema in here: either implement _AbstractEventFactory_ and define programmatically the _EventType_ by using the _EventTypeBuilder_ or use the _SensorEventFactoryExtendedJsonSchemaImpl_ and describe the _EventType_ using JSON Schema. In most cases it is advised to use the second way as it will just require a connector restart if the schema changes (keep in mind that in this case the _EventType_ in OUP also needs to be updated). For using the _SensorEventFactoryExtendedJsonSchemaImpl_ , add _connector-sdk-schema_ as a dependency to the project if not done previously.

An example definition for the _EventType_ defined in the **Add PreProcessing** part above:

<img width="808" alt="image" src="https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102658834/bf883fd3-13b0-4a02-9a98-2e939ac7990c">

<img width="700" alt="image" src="https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102658834/ee2fc877-06ce-4a4a-a615-b6d1efad4b50">

Starting from the top:
* _sensorEventFactory_ just defines which class should be used for the creation of the _EventType_ .
* _sensorEventFactoryConfig_ and schemas provide the definition(s) for the different schema(s)/EventType(s)
* each _schema_ has a title which will be the name of the _EventType_ later, a list of properties with their types and comments (comments are optional) and it defines which properties are mandatory (_required_) and which properties (_primaryKey_) will be used for the creation of the Sensors’s ID (called _SID_).
The data coming to _sensorEventFactory_ must be in the format that is defined in here. If this is not the case the SDK won’t be able to map the raw data to the correct _EventType_ and will complain and drop the events.

## The StatementsConfig

With the statement config one can configure Statements (Esper Statements) and their targets (Update Listener on OUP). This is optional, if there are not any statements present when writing the Connector, they can be added (or changed, deleted etc.) later through the OUP APIs.

An example configuration for out testing _EventType_ :

<img width="576" alt="image" src="https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102658834/3455787a-d78b-4ba0-9535-3c1a1ea29ffe">
<img width="715" alt="image" src="https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102658834/8f57314b-dc45-4b59-a2eb-f63c22bbecab">

- _MyTestsEventTypeTypeStatement_ is the name of the _Statement_, later it can be found when OUP is queried for all the statements.
- query defines the Esper query, in this example we will just select everything (every property) of the _MyTestsEventType_

_targets_ provide an array of recipients for the _query’s_ result. In this example two targets are used, there should be “no limit” to the number of targets, but there is a limit of the types. Allowed are only http recipients and the WS provider of the Outbound Module.

## The EventSender and the EventLogger

At the end of the config, you will see configuration of the _EventSender_ and the _EventLogger_ :

<img width="520" alt="image" src="https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102658834/12000392-b224-4dc3-bc27-4e6d22a53142">

As previously explained the _EventSender_ will send the data to the Inbound and the _EventLogger_ can be used to log events that were sent. Configure them accordingly. The addresses are configured through _eventSenderAddresses_ object which is part of the _SDKConnectorVerticle_.

At the end the simple Connector as described here sends data to OUP and provides an overview of how to use the SDK.

For further help, please refer to the open published connectors provided in https://github.com/DKSR-Data-Competence-for-Cities-Regions/Connector_Library

## Building and Executing the connector

After adding the required code and configuration, run below command to build the connector.

`mvn clean install`

For running the connector run the below command by passing the config file as parameter

`java -jar .\target\<connector_project>-fat.jar -conf config.json`