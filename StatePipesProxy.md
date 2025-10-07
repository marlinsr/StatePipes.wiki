StatePipesProxy Class

Summary

StatePipesProxy acts as a client-side proxy for a
remote StatePipes service instance, allowing a local service to interact
with a state machine that resides in a different process. It implements
the IStatePipesService interface, making the remote communication
transparent to the calling code.

Declaration

csharp

_**public class StatePipesProxy : IStatePipesService**_

Use code with caution.

Remarks

- **Purpose**: The primary purpose of this class is to facilitate
  communication across service boundaries, adhering to the principles of
  a microservices architecture. It allows the local service to send
  commands, query connection status, and perform
  other IStatePipesService operations on a remote instance.
- **Encapsulation**: StatePipesProxy encapsulates all the details of
  inter-process communication, such as message serialization, message
  bus integration (via RabbitMQ), and network transport. The consumer of
  the proxy simply interacts with the
  standard IStatePipesService interface.
- **Dynamic Creation**: Instances of StatePipesProxy are typically
  composed and instantiated at application startup by
  a StatePipesProxyFactory based on the ProxyConfigurations defined in
  the ServiceConfiguration. This allows for flexible and declarative
  configuration of remote service dependencies.
- **Usage**: The proxy is designed to be injected into business logic
  classes or other services that need to interact with a remote state
  machine. It provides a clean, dependency-inverted way to send commands
  and receive feedback without being tightly coupled to the remote
  service\'s implementation. 

Implemented Interfaces

- IStatePipesService: Provides the public API for the statepipes
  functionality.

Properties

**Property Name:** IsConnectedToBroker

**Type:** bool

**Description:** A read-only property indicating the connection
status of the underlying message bus with the remote message broker
(e.g., RabbitMQ).

**Property Name:** IsConnectedToService

**Type:** bool

**Description:** A read-only property that
returns true when the proxy receives regular, incrementing
heartbeats from the remote service, indicating that the service is alive
and responsive.

Methods

**Method Name:** void Start()

**Description:** Establishes communications with the RabbitMQ
message broker. This method is responsible for setting up all necessary
exchanges and queues for the EventBus and ResponseBus to receive events
from the remote service.

**Method Name:** void Stop()

**Description:** Closes the connection with the RabbitMQ message
broker, shutting down communication channels. This should be called to
gracefully release resources when the proxy is no longer needed.

**Method Name:** void SendCommand\<TCommand\>(TCommand command)

**Description:** Sends a command to the remote state machine\'s
command bus for asynchronous processing.

**Method Name:** void SubscribeConnectedToService(EventHandler
onConnected, EventHandler onDisconnected)

**Description:** Subscribes a handler to receive notifications
whenever the IsConnectedToService property changes its
value.

**Method Name:**  void UnsubscribeConnectedToService(EventHandler onConnected, EventHandler onDisconnected)

**Description:** Unsubscribes a previously registered handler
from notifications for the IsConnectedToServiceproperty.

**Method Name:** void Subscribe\<TEvent\>(Action\<TEvent, BusConfig,
bool\> handler)

**Description:** Registers a handler for a specific event type
(TEvent) published by the remote service. This provides a
way for the local service to react to events occurring in the remote
state machine.

**Method Name:** void UnSubscribe\<TEvent\>(Action\<TEvent, BusConfig, bool\> handler)

**Description:** Unregisters a handler for a specific event type (TEvent).
