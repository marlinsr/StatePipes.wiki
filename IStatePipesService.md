==============================================

bool IsConnectedToBroker { get; }

Summary

The IsConnectedToBroker property provides a read-only boolean value
indicating the current connection status of the IStatePipesService with
its message broker, which in this case is a RabbitMQ instance. This is a
crucial property for monitoring the health of the service and its
ability to communicate with the message queue. 

Declaration

csharp

**bool* *IsConnectedToBroker {* *get**; }**

Property Value

true if the service is actively connected to the RabbitMQ broker;
otherwise, false. 

Remarks

- **Purpose**: The primary purpose of this property is to provide a
  quick and reliable way to check the status of the service\'s
  connection to the message queue. This is vital for implementing
  robust, fault-tolerant applications.

- **Behavior**: The property\'s value reflects the current, real-time
  connection state. It does not perform a connection attempt itself but
  rather reports on the state of the connection managed by the
  underlying implementation of IStatePipesService.

- **Usage Scenarios**:

  - **Health Checks**: Can be used in application health checks to
    report on the service\'s dependencies. A failed connection would
    cause the health check to fail, signaling an issue with the
    messaging infrastructure.
  - **UI/Diagnostics**: In a monitoring or diagnostic interface, this
    property can be displayed to give administrators a clear view of the
    service\'s health.
  - **Error Handling**: Applications can use this property to trigger
    specific error handling or logging logic. For example, if a publish
    operation fails and IsConnectedToBroker is false, the application
    knows the problem is with the broker connection rather than the
    message itself.

- **Implementation**: The underlying IStatePipesService implementation
  is responsible for managing the connection to the RabbitMQ broker. The
  value of this property is a reflection of the IsOpen property on the
  .NET RabbitMQ client\'s connection object. This logic would typically
  be managed internally by the StatePipes service to handle automatic
  reconnection attempts and connection state changes. 

==============================================

void SendCommand\<TCommand\>(TCommand command)

Summary

Sends a command to the state machine\'s single-threaded command bus for
processing. This is the primary entry point for external business logic
to trigger state-changing events within the StatePipes service.

Declaration

csharp

**void* *SendCommand\<TCommand\>(TCommand command)**

**where* *TCommand :* *class**, ICommand**

Use code with caution.

Type Parameters

- ********TCommand********: The type of the command to be sent. It must
  be a reference type (class) and implement the ICommand interface,
  which defines the contract for command objects in the system. 

Parameters

- ********command********: The command object instance to be enqueued
  for execution. This object contains all necessary data for the state
  machine to process the command, such as its type and any associated
  data. 

Remarks

- **Command Immutability**: Commands are expected to be immutable,
  meaning their state should not change after they are created. The
  command object is a statement of intent that is processed at a later
  time by the service. Ensuring immutability provides several benefits:

  - **Predictability**: It prevents race conditions and unexpected side
    effects that can arise from multiple parts of the application
    attempting to modify the same command object.
  - **Thread Safety**: Immutable commands are inherently thread-safe and
    can be safely passed between threads, which is important in the
    single-threaded message loop architecture.
  - **Traceability and Debugging**: If an issue arises, you can be sure
    that the command object received by the bus is identical to the one
    sent by the business logic, simplifying debugging and auditing.

- **Triggers and Non-Triggers**: Commands can be categorized into two
  groups:

  - **Triggers**: The majority of commands sent to the service will be
    triggers for the state machine. These command objects should derive
    from the BaseTriggerCommand \[2.1\].
  - **Other Commands**: A few specialized commands are not triggers and
    do not derive from BaseTriggerCommand. These are typically used for
    internal service communication or system-level actions and can be
    found in the StatePipes/Messages directory of the repository
    \[2.2\].

- **Asynchronous Execution**: Although this method is synchronous, the
  command is immediately enqueued onto a single-threaded bus for later
  processing. This ensures that command execution is serialized and
  non-blocking, maintaining the integrity and predictability of the
  state machine.

- **Triggering State Transitions**: The StatePipes service processes the
  command by associating it with a specific action or guard condition
  defined within the state machine. This can cause a state transition or
  trigger an action based on the command\'s content.

- **Error Handling**: The command queue provides a resilient mechanism.
  If the service experiences a transient issue, the command remains in
  the queue and will be processed once the service recovers, preventing
  message loss.

- **Thread Safety**: This method is safe for calling from multiple
  threads. The underlying implementation ensures that all commands are
  processed sequentially on a single dedicated thread, eliminating the
  need for external locking. 

