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

Inbound verticles are responsible for obtaining data from remote sources. This can be done by polling a specific URL via REST, reading a file, polling an FTP source or by offering an endpoint where data can be pushed. Several default / helper implementations can be found in the _connector-sdk-inbound_ package, before implementing your own solution check if there is already a suitable verticle which you could extend or directly use.
For example, if we would like to request/poll the data from an HTTP endpoint, we could use the _HttpRequestVerticle_ and configure it like this:


***

![image](https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Connector-SDK/assets/102658834/b5bd9775-d1ae-4eab-a868-666c8f2be9c2)


***

* _inputAddress_ is the EventBus-Address on which the verticle will wait for a message and if such arrives the request will be executed.
* _outputAddress_ where the result should be sent to
* _host_, _port_, _path_, _parameters_, _headers_ configure the request itself. What is the path of the request, which parameters to use for it what are the needed headers. Notice that in path we have a {0} and in parameters we have a list of lists. The _{0}_ is a place holder for
_754d9c47-a521-44eb-85ec-13bd7933bde6_, you can have more than one parameter in each request (currently no upper bound is defined) defined by _{n}_ (where n is an integer) and if you define a new list like _[“11234test”]_ this will result in another request to the EventType API.
* _encrypted_, _trustAll_, _pipelining_ can be used to specify things like is this endpoint using https, should the hostname be validated and if http 1.1 pipelining should be used or not.