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