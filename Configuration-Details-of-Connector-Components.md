The verticles mentioned in [Connector Components](https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/wiki/Components-of-the-Connector) need to be deployed in a certain order for the Connector SDK to understand and create the correct workflows for the data to pass between the Vert.X verticles.

## deploymentOrder

The **_deploymentOrder_** defines the order in which the verticles are deployed. You should make sure to start the first verticle in the chain (i.e., either the _InboundTriggerVerticle_ or the _InboundVerticle_ ) last so there is no incoming data before the chain is completely set up. Inside of each deployment a couple of things will need to specify:
* _verticle_ : defines the full path of the class that implements/represents this verticle.
* _instances_ : defines the number of instances of this verticle you would like to deploy.
* _isWorker_ : if this is a [worker verticle](https://vertx.io/docs/vertx-core/java/#worker_verticles). These are special types of verticles that will run on the worker pool instead of the event loop. They are designed for calling blocking code (for example read from a Database) and they “won’t” block the event loop.
* _isMultiThreaded_ : this is not supported in the current version of the SDK and can be skipped.

An example defining a couple of verticles for a connector:

***

![image](https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102658834/2e9cfac3-216d-4f85-82a0-fc603554b915)


***

In the current version of the SDK if you keep the values of the _instances_ to 1, _isWorker_ and _isMultiThreaded_ both to false you could skip setting them completely and just leave the _verticle_ property. The SDK will then use the default values of 1 instance and both Boolean to false.

## InboundTriggerVerticle

Inbound triggers are used for connectors that poll a data source at regular intervals. This is done by simply triggering an event in a certain interval which is sent to the actual _InboundVerticle_ via the Vert.x event bus.


***
![image](https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102658834/3285b0f9-7af4-42d0-934d-ef1ed5540b03)

***
* _outputAddress_ defines the EventBus-Address target that the _InboundTriggerVerticle_ will send a message to.
* _period_ defines the time in milliseconds the verticle will wait until it sends a trigger.

## InboundVerticle

Inbound verticles are responsible for obtaining data from remote sources. This can be done by polling a specific URL via REST, reading a file, polling an FTP source or by offering an endpoint where data can be pushed. Several default / helper implementations can be found in the _connector-sdk-inbound_ package, before implementing own solutions, check if there is already a suitable verticle which you could extend or directly use.
For example, if we would like to request/poll the data from an HTTP endpoint, we could use the _HttpRequestVerticle_ and configure it like this:


***

![image](https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102658834/b5bd9775-d1ae-4eab-a868-666c8f2be9c2)

***

* _inputAddress_ is the EventBus-Address on which the verticle will wait for a message and if such arrives the request will be executed.
* _outputAddress_ where the result should be sent to
* _host_, _port_, _path_, _parameters_, _headers_ configure the request itself. What is the path of the request, which parameters to use for it what are the needed headers. Notice that in path we have a {0} and in parameters we have a list of lists. The _{0}_ is a place holder for
_754d9c47-a521-44eb-85ec-13bd7933bde6_, you can have more than one parameter in each request (currently no upper bound is defined) defined by _{n}_ (where n is an integer) and if you define a new list like _[“11234test”]_ this will result in another request to the EventType API.
* _encrypted_, _trustAll_, _pipelining_ can be used to specify things like is this endpoint using https, should the hostname be validated and if http 1.1 pipelining should be used or not.

## PreProcessorVerticle

The _PreProcessorVerticle_ is used for preprocessing (applying a series of Commands to incoming data). Incoming data can be anything encoded as a _io.vertx.core.buffer.Buffer_. The configured commands are then responsible of handling/transforming that data. The result must be a _List<io.vertx.core.json.JsonObject>_ which is then forwarded further.
An example of configuring the _PreProcessorVerticle_ :

<img width="887" alt="image" src="https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102658834/4a145e15-8336-4356-b723-23be3f719018">

The example will use the _InjectCommand_ to insert the property _test_ with the value _inject value_ to each event that passes through the command. There are multiple Commands like this one which can be used directly from the SDK.
Of course, such commands can be individually created if they are needed. For this the abstract class Command needs to be extended. The commands inside of the _PreProcessorVerticle_ are optional if data comes in the correct format then it can be skipped.


## SDKConnectorVerticle

The _SDKConnectorVerticle_ assists in connecting to the UP management (which holds configuration information like known sensors, event types, categories, connectors etc.). To be able to do its work, a _UPManagement_ object must be instantiated.
The credentials JsonObject requires the following structure:

<img width="353" alt="image" src="https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102658834/5c0e1cb3-6ac9-4e9e-89ec-fab50ee86ff7">

For the ConnectorSDK to work correctly, the following parameters should be provided:
• **Connector Name**: A unique name for the connector
• **Statement configuration** (optional) holds predefined complex event processing rules which should be created by the connector SDK.

<img width="769" alt="image" src="https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102658834/3475745a-55b0-4bf8-b424-b51e1b049315">

## Adding Factories

Factories are used to automatically create the sensor, category and event type configuration on OUP and are configured as part of the _SDKConnectorVerticle_.

<img width="728" alt="image" src="https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102658834/736b2996-57d6-4ef0-81d3-92049add0199">

The sensor factory creates the description of a Sensor and must implement the _SensorFactory_ interface.

<img width="852" alt="image" src="https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102658834/4a2fb19c-80c3-48cb-81b4-45729b115d2f">

Within a category multiple sensors can be grouped. The Category factory must implement the
_CategoryFactory_ interface. As with the _SensorFactory_ , a default implementation is provided (which always returns null and thus no category for the connector will be created or used), or you can create a custom one.

<img width="776" alt="image" src="https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102658834/2391dca0-0cdf-429d-8e1d-279ef5b6ffb9">

The sensor event factory transforms the raw data into a _SensorEvent_ object and has to implement the _SensorEventFactory_ interface. Please note that there is no default implementation as the created sensor events are specific to the respective data structure of the incoming data (a.k.a the Event Type Schema).

<img width="829" alt="image" src="https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102658834/be1a7b4d-9312-455b-aeaa-84d8fe57f584">

The _SensorEvent_ itself holds the information of the event type which describes the parameters of an event. The event type also requires the definition of one or more primary keys which can be used to identify a physical sensor (see example below).





