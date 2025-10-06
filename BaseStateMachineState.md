
================================_**Fire helper method documentation**_=====

This documentation describes the expected implementation and usage of a
protected Fire helper method within a state class inheriting
from BaseStateMachineState.

Fire(TTrigger trigger)

Initiates a state transition by firing a specified trigger on the parent
state machine. This protected method provides a safe and encapsulated
way for a state to request a transition without needing direct knowledge
of the state machine\'s internal mechanics.

**Summary**\
This method is intended to be called by a state\'s internal logic, such
as in OnEntry or OnExit actions, or from guard clauses that determine if
a transition is permitted. The state machine\'s configuration defines
which transitions are valid for the current state and the given trigger.

**Signature**\
protected void Fire(TTrigger trigger)

**Parameters**

- TTrigger trigger: The trigger to fire on the state machine. The
  type TTrigger is a generic type defined by the state machine\'s
  configuration.

**Behavior**

- **Encapsulation:** The method abstracts the process of firing a
  trigger, allowing the derived state class to focus on its own entry
  and exit logic.
- **Delegation:** It delegates the firing of the trigger to the parent
  state machine instance. This ensures that the state machine\'s
  transition rules are enforced.
- **Transition Queue:** In state machine libraries that support queuing,
  this trigger may not be processed immediately, but rather added to a
  queue to be processed after the current transition is complete.
- **Error Handling:** If a trigger is fired that is not permitted for
  the current state, an InvalidOperationException is typically thrown by
  the underlying state machine framework.

**Developer Notes**

- **Run-to-completion:** Be mindful of the state machine\'s firing mode.
  If firing a trigger from within an OnEntry or OnExit action, the new
  transition may be queued until the current one is finished.
- **Avoid infinite loops:** Care must be taken to avoid firing a trigger
  that causes an immediate re-entry into the same state, potentially
  creating an infinite loop.

================================_**FireExternal helper method documentation**_=====

This documentation describes the expected implementation and usage of a
protected FireExternal helper method within a state class inheriting
from BaseStateMachineState. It provides a mechanism for
cross-state-machine communication.

FireExternal(IStateMachine\<TState, TTrigger\> targetStateMachine,
TTrigger trigger)

Initiates a state transition by firing a specified trigger on
a *different* state machine instance. This is a protected method that
enables a state to directly influence the state of another, related
state machine, promoting coordination between distinct, encapsulated
stateful components.

**Summary**\
This method is used when a state\'s internal logic or a guard condition
needs to trigger an event in a separate state machine. This pattern is
common in complex systems with interdependent, but independently
managed, processes. It is used to avoid tight coupling by signaling an
event rather than directly calling methods on the target state machine.

**Signature**\
protected void FireExternal(IStateMachine\<TState, TTrigger\>
targetStateMachine, TTrigger trigger)

**Parameters**

- IStateMachine\<TState, TTrigger\> targetStateMachine: An instance of
  the target state machine on which to fire the trigger. This instance
  must be provided to the state class, typically during its construction
  or through a property.
- TTrigger trigger: The trigger to fire on the targetStateMachine. The
  type TTrigger must be consistent with the trigger type of the target
  state machine.

**Behavior**

- **Decoupled Communication:** Enables states to communicate with other
  state machines without maintaining direct knowledge of their internal
  implementation details. The targetStateMachine and the trigger are the
  only necessary inputs.
- **Asynchronous Impact (Potential):** Depending on the target state
  machine\'s configuration (e.g., FiringMode.Queued), the external
  trigger may not be processed immediately. This allows the current
  transition to complete before a new one begins in the target state
  machine.
- **Validation:** The target state machine is responsible for validating
  if the fired trigger is permitted in its current state. If not,
  an InvalidOperationException will be thrown by the target state
  machine\'s framework.
- **Dependency Management:** For this method to work,
  the BaseStateMachineState or its derived class must have access to a
  reference to the targetStateMachine. This is often managed through
  dependency injection or by passing the reference during state
  initialization.

**Developer Notes**

- **State Machine Boundaries:** The FireExternal method is an explicit
  way to manage communication between distinct state machine instances.
  Ensure that the logic for which state machine to trigger is clear to
  prevent unintended side effects.

- **Initialization:** The reference to the external state machine
  (targetStateMachine) should be robustly managed. A null reference
  could lead to a NullReferenceException.

================================_**SendCurrentStatus helper method documentation**_=====

This documentation describes the expected implementation and usage of
the protected SendCurrentStatus helper method within a state class that
inherits from BaseStateMachineState \[\]. This method is used to cause
the parent state machine to emit a StateStatusEvent, publishing the
event to the StatePipe service\'s EventBus \[pub/sub\] for external
subscribers \[\].

SendCurrentStatus()

Triggers the parent state machine to publish a StateStatusEvent to the
StatePipe service\'s EventBus \[pub/sub\] \[\]. This protected method
provides a standardized way for any state within the state machine to
signal that its status should be broadcast.

**Summary**\
This helper method is designed for scenarios where external systems need
to be notified of the state machine\'s current status \[\]. It provides
a consistent, centralized mechanism for states to trigger a status event
that is then dispatched via the EventBus, ensuring all interested
parties can receive the update \[\]. 

**Signature**\
protected void SendCurrentStatus()

**Behavior**

1.  **Event Generation:** When called, the parent state machine is
    instructed to generate a StateStatusEvent. This event contains
    information about the state machine\'s current state \[\].
2.  **Publishing to EventBus:** The StateStatusEvent is then published
    to the StatePipe service\'s EventBus \[pub/sub\]. This makes the
    event available for any subscribers, such as other microservices,
    logging services, or monitoring tools \[\].
3.  **Encapsulation:** The method hides the complexity of event
    generation and dispatching. The derived state class does not need to
    know the specific communication channel or the format of the status
    event. It simply calls SendCurrentStatus() to request the update
    \[\].
4.  **Asynchronous Communication:** The act of sending the event is
    typically asynchronous \[\]. The method call itself completes
    quickly, and the status event is handled by the event dispatching
    mechanism in the background. 

**Developer Notes**

- **External Integration:** This method is valuable for state machines
  integrated into a larger, event-driven system where the StatePipe
  EventBus is the central communication channel \[\].

- **Event Structure:** The StateStatusEvent structure, defined
  in StatePipes/Messages/StateStatusEvent.cs, dictates what information
  is broadcast to subscribers. This will typically include the current
  state and other relevant details \[\]. 

================================_**SendCurrentStatusAllStateMachines() helper method documentation**_=====

This documentation describes the expected implementation and usage of
the protected SendCurrentStatusAllStateMachines() helper method within a
state class that inherits from BaseStateMachineState. This method
triggers the parent state machine to collect and publish a comprehensive
status event, AllStateStatusEvent, for all state machines active within
the current process. 

SendCurrentStatusAllStateMachines()

Triggers the parent state machine to compile and publish
an AllStateStatusEvent to the StatePipe service\'s EventBus \[pub/sub\].
This protected method allows a state to initiate a system-wide status
broadcast, with the parent state machine handling the collection and
publishing of information for all state machines it manages within the
current process. 

**Summary**\
This helper method is designed for scenarios where external systems
require a full, consolidated view of the status of all active state
machines within the application. Unlike SendCurrentStatus(), which
reports on a single machine, this method orchestrates a system-wide
report that is published by the invoking state machine\'s parent. 

**Signature**\
protected void SendCurrentStatusAllStateMachines()

**Behavior**

1.  **System-Wide Trigger:** When called from a state, this method
    signals the parent state machine to perform a system-wide status
    collection.
2.  **Comprehensive Event Generation:** The parent state machine is
    responsible for querying all other state machines active within the
    process to gather their individual status information. This data is
    aggregated into a single AllStateStatusEvent.
3.  **Publishing to EventBus:** The parent state machine then publishes
    the AllStateStatusEvent to the StatePipe service\'s EventBus
    \[pub/sub\]. This event, containing a complete snapshot of all state
    machines\' statuses, is then available for subscribers to consume.
4.  **Encapsulation:** The method abstracts the complexity of
    coordinating the status report from the individual states. A derived
    state class simply calls SendCurrentStatusAllStateMachines() to
    initiate the system-wide report, without needing knowledge of other
    state machines or the publishing process.
5.  **Asynchronous Communication:** The method call is asynchronous. The
    subsequent collection and publishing of
    the AllStateStatusEvent occur in the background, allowing the
    calling state to continue its own execution. 

**Developer Notes**

- **Event Structure:** The AllStateStatusEvent structure, defined
  in StatePipes/Messages/AllStateStatusEvent.cs, will contain the status
  of each individual state machine. External subscribers must be aware
  of this structure to correctly interpret the event.

================================_**GetCurrentStateForExternal\<TStateMachine\>() helper method documentation**_=====

This documentation describes the expected implementation and usage of
the protected GetCurrentStateForExternal\<TStateMachine\>() helper
method within a state class that inherits from BaseStateMachineState.
This method allows a state to retrieve the current state of a different,
specified state machine within the same process. 

GetCurrentStateForExternal\<TStateMachine\>()

Retrieves the current state of a specific state machine, identified by
its type TStateMachine, running within the current process. This
protected method provides a way for a state to query the status of
another, related state machine for coordination purposes. 

**Summary**\
This helper method is useful for implementing coordination logic between
different state machines. For instance, one state machine might need to
check if another has reached a specific state before it can proceed with
a transition. It removes the need for direct, hard-coded dependencies
between state machines by abstracting the lookup and retrieval of state
information. 

**Signature**\
protected string GetCurrentStateForExternal\<TStateMachine\>() where
TStateMachine : class, IStateMachine

**Parameters**

- TStateMachine: The type of the state machine whose current state is to
  be retrieved. This type must implement the IStateMachine interface,
  ensuring it is a valid state machine managed by the StatePipe
  framework. 

**Return Value**

- string: A string representing the current state of the
  specified TStateMachine instance. The string represents the class name
  for the state it is identifying.

**Behavior**

1.  **State Machine Lookup:** The method queries the StatePipe service
    for a state machine instance that matches the provided generic
    type TStateMachine.
2.  **Current State Retrieval:** If an instance is found, the method
    retrieves its current state.
3.  **Encapsulation:** The method encapsulates the process of locating
    the correct state machine instance and retrieving its state, hiding
    this complexity from the calling state.
4.  **Error Handling:** If no state machine of the specified
    type TStateMachine is found within the current process, an exception
    (e.g., InvalidOperationException) is typically thrown, indicating
    that the requested state machine does not exist. 

**Developer Notes**

- **Process Scope:** This method only works for state machines that are
  active within the same application process.

================================_**SendCommand\<TTriggerCommand\>(TTriggerCommand command) helper method documentation**_=====

This documentation describes the expected implementation and usage of
the protected SendCommand\<TTriggerCommand\>() helper method within a
state class inheriting from BaseStateMachineState. This method is used
to send a trigger command to the StatePipe service\'s CommandBus, which
automatically routes the command to the appropriate state machine.

SendCommand\<TTriggerCommand\>(TTriggerCommand command)

Sends a specified trigger command to the StatePipe service\'s CommandBus
for processing. The CommandBus is responsible for automatically routing
the command to the correct state machine instance based on the
command\'s metadata.

**Summary**\
This helper method provides a robust and decoupled mechanism for
initiating actions on any state machine within the application,
regardless of whether it\'s the parent state machine or a different one.
It is particularly useful in distributed or microservices architectures
where different components need to communicate in a loosely coupled
manner.

**Signature**\
protected void SendCommand\<TTriggerCommand\>(TTriggerCommand command)
where TTriggerCommand : BaseTriggerCommand

**Parameters**

- TTriggerCommand command: An instance of a command object that inherits
  from BaseTriggerCommand. This command object contains the necessary
  information for the CommandBus to route it correctly, such as
  the StateMachineType property \[\].

**Behavior**

1.  **Command Creation:** The calling code creates an instance of
    a BaseTriggerCommand subclass, populating it with any data required
    for the target state machine to process the trigger.
2.  **Dispatch to CommandBus:** The SendCommand() method sends this
    command object to the StatePipe service\'s CommandBus.
3.  **Automatic Routing:** The CommandBus inspects
    the StateMachineType property of the TTriggerCommand to identify the
    correct state machine instance to receive the trigger.
4.  **Trigger Processing:** The target state machine receives the
    command and processes it according to its configured transitions and
    handlers.
5.  **Asynchronous Operation:** The command is sent asynchronously.
    The SendCommand() method call completes immediately, and the command
    is processed by the target state machine at a later, non-blocking
    time.

**Developer Notes**

- **Command Definition:** For each type of trigger you need to send via
  the CommandBus, you must define a concrete class inheriting
  from BaseTriggerCommand. This class must correctly specify the target
  state machine type via its StateMachineType property for proper
  routing \[\].
- **Loose Coupling:** The CommandBus design promotes loose coupling, as
  the sender state machine doesn\'t need a direct reference to the
  receiver state machine. It only needs to know the command type. Prefer
  this method over Fire.

================================_**PublishEvent\<TEvent\>(TEvent ev) helper method documentation**_=====

This documentation describes the expected implementation and usage of
the protected PublishEvent\<TEvent\>() helper method within a state
class that inherits from BaseStateMachineState. This method publishes an
event to the StatePipe service\'s EventBus for a publish/subscribe
(pub/sub) pattern.

PublishEvent\<TEvent\>(TEvent ev)

Publishes a specified event object to the StatePipe service\'s EventBus.
This protected method allows any state within a state machine to
broadcast an event to all interested subscribers in a decoupled and
asynchronous manner.

**Summary**\
This helper method is a fundamental component of the event-driven
architecture promoted by StatePipes. It is used to notify other
components, services, or logging systems about significant occurrences
without creating direct dependencies. This fosters loose coupling and
promotes greater system flexibility.

**Signature**\
protected void PublishEvent\<TEvent\>(TEvent ev) where TEvent : class,
IEvent

**Parameters**

- TEvent ev: The event object to be published. This object can be of any
  class type that assignable to IEvent that represents a significant
  event in the system.

**Behavior**

1.  **Event Dispatch:** The PublishEvent() method takes the provided
    event object and sends it to the StatePipe service\'s EventBus.
2.  **Asynchronous Communication:** The publishing process is
    asynchronous. The call to PublishEvent() returns immediately, and
    the event is processed and delivered to subscribers in the
    background. This prevents the publisher from being blocked while
    waiting for subscribers to handle the event.
3.  **Decoupling:** The publisher (the state class calling the method)
    has no knowledge of who the subscribers are or how they will process
    the event. It simply broadcasts the event, and any component that
    has subscribed to that specific event type will receive it.
4.  **No Return Value:** As this is a fire-and-forget operation, the
    method does not return a value. The event bus is responsible for the
    successful delivery of the event to subscribers.

**Developer Notes**

- **EventBus Setup:** For this method to function, the StatePipe
  service\'s EventBus must be correctly configured and running. The
  EventBus is the central component that receives and routes the events.
- **Subscriber Logic:** Any external components that need to react to
  these events must explicitly subscribe to the specific event types
  they are interested in. The EventBus ensures that only relevant events
  are delivered to each subscriber.
- **Idempotency:** Because events can be delivered asynchronously,
  subscribers should be designed to be idempotent---that is, they can
  handle receiving the same event multiple times without causing side
  effects.

================================_**SendResponse\<TEvent\>(TEvent ev, BusConfig responseInfo) helper method documentation**_=====

This documentation describes the expected implementation and usage of
the protected SendResponse\<TEvent\>() helper method within a state
class that inherits from BaseStateMachineState. This method is used to
send a direct, one-to-one response to a specific receiver using the
StatePipe service\'s **ResponseBus**. 

SendResponse\<TEvent\>(TEvent ev, BusConfig responseInfo)

Sends a specified event object directly to a single, designated
recipient on the StatePipe service\'s **ResponseBus**. This protected
method facilitates a request-response style of communication within an
event-driven architecture by providing a mechanism to complete a
communication loop. 

**Summary**\
This method is used for point-to-point messaging, in contrast
to PublishEvent() which broadcasts to multiple
subscribers. SendResponse() is crucial for scenarios where a specific
state or service needs to respond directly to the component that
initiated the request, ensuring a two-way communication channel is
completed. 

**Signature**\
**protected void SendResponse\<TEvent\>(TEvent ev, BusConfig
responseInfo) where TEvent : class,* *IEvent**

**Parameters**

- TEvent ev: The event or response object to be sent. This object
  encapsulates the data being returned to the requestor.
- BusConfig responseInfo: A configuration object that contains the
  specific routing information required to deliver the event directly to
  the receiver. This information is typically provided by the original
  request and contains details like the queue name or return address. 

**Behavior**

1.  **Response Dispatch:** The SendResponse() method takes the provided
    event object and the responseInfo and sends it to the StatePipe
    service\'s **ResponseBus**.
2.  **Direct Routing:** The **ResponseBus** uses the routing information
    contained in BusConfig responseInfo to deliver the event directly to
    the designated receiver. This is a targeted, point-to-point
    delivery.
3.  **Encapsulation:** The method encapsulates the complexity of direct
    message routing. The derived state class only needs
    the responseInfo from the original request and doesn\'t require
    knowledge of the underlying messaging protocol.
4.  **Asynchronous Communication:** This is an asynchronous operation.
    The SendResponse() method call returns immediately, and the response
    is delivered in the background. 

**Developer Notes**

- **Request-Response Pattern:** This method is the direct response
  mechanism for request-based triggers. It completes the two-way
  communication cycle by sending a message back to the sender of the
  original request.
- **ResponseInfo Handling:** It is critical to ensure that the BusConfig
  responseInfo from the original request is correctly preserved and
  passed to the SendResponse() method. Without it,
  the **ResponseBus** will not know where to route the response.

================================_**CreateDelayedMessageSender\<TMessage\>() helper method documentation**_=====

This documentation describes the expected implementation and usage of
the protected CreateDelayedMessageSender\<TMessage\>() helper method
within a state class that inherits from BaseStateMachineState. This
method is used to create an IDelayedMessageSender instance, which
provides a simple and reliable way to schedule messages to be sent in
the future.

CreateDelayedMessageSender\<TMessage\>()

Creates and returns an IDelayedMessageSender instance specifically for
sending messages of type TMessage. This helper method is primarily
intended for use within a state\'s constructor or initialization logic
to set up timers that will send a TMessage (which can be a trigger or an
event) at a specified time.

**Summary**\
This method abstracts the complexities of timer and message scheduling,
providing a clean, encapsulated way for a state to define and manage its
time-based behaviors. It is crucial for implementing timeouts, periodic
checks, and other time-dependent logic within a state machine.

**Signature**\
protected IDelayedMessageSender\<TMessage\>
CreateDelayedMessageSender\<TMessage\>() where TMessage : class

**Parameters**

- TMessage: The type of the message (either a BaseTriggerCommand or an
  event class) that will be sent by the delayed message sender.

**Return Value**

- IDelayedMessageSender\<TMessage\>: An instance
  of IDelayedMessageSender, which provides methods for scheduling the
  sending of a message.

**Behavior**

1.  **Creation:** The method creates an instance of a component that
    implements the IDelayedMessageSender interface.
2.  **Scheduling Abstraction:** The returned IDelayedMessageSender hides
    the underlying timer and messaging infrastructure, providing simple
    methods like StartOneShot(TimeSpan dueTime, TMessage message) for
    one-shot delays and StartPeriodic(TimeSpan period, TMessage
    message) for recurring messages.
3.  **Encapsulation:** The helper method encapsulates the creation
    logic, allowing the state class to focus on *what* needs to be
    scheduled, not *how*.
4.  **Integration:** The IDelayedMessageSender is tightly integrated
    with the StatePipe service, ensuring that when the timer expires,
    the message is correctly routed to the CommandBus (for triggers) or
    EventBus (for events).

**Developer Notes**

- **Message Type:** The generic parameter TMessage can be any class, but
  for it to be processed correctly, it should either inherit
  from BaseTriggerCommand (for sending to the CommandBus) or be a simple
  event class (for publishing to the EventBus).
- **Cancellation:** It is crucial to manage the lifecycle of the timer.
  The Stop() method should be called when the state is exited to prevent
  messages from being sent after the state machine has moved on.
- **State Machine Scope:** The timers and scheduled messages created
  by CreateDelayedMessageSender() are scoped to the state machine
  instance and its process. They will not persist across application
  restarts.

================================_**GetCurrentTrigger\<TTriggerCommand\>() helper method documentation**_=====

This documentation describes the expected implementation and usage of
the protected GetCurrentTrigger\<TTriggerCommand\>() helper method
within a state class that inherits from BaseStateMachineState. This
method allows a state to retrieve the specific instance of the trigger
command that caused a transition.

GetCurrentTrigger\<TTriggerCommand\>()

Retrieves the instance of the trigger command that either:

- Caused the transition to the current state, if called within
  an OnEntry method.
- Is being evaluated by a guard action, if called within that guard
  method.

**Summary**\
This helper method provides context to a state\'s internal logic by
allowing it to inspect the details of the command that initiated the
current action or state change. This is critical for implementing state
behavior that depends on the data carried by a specific trigger
instance.

**Signature**\
protected TTriggerCommand GetCurrentTrigger\<TTriggerCommand\>() where
TTriggerCommand : BaseTriggerCommand

**Parameters**

- TTriggerCommand: The specific type of the trigger command to retrieve.

**Return Value**

- TTriggerCommand: An instance of the trigger command that caused the
  transition or initiated the guard evaluation.

**Behavior**

1.  **Contextual Retrieval:** The method uses the state machine\'s
    internal context to retrieve the trigger instance.
2.  **Type-Safe Access:** The use of generics (\<TTriggerCommand\>)
    ensures that the retrieved trigger is of the correct type,
    preventing casting errors.
3.  **Encapsulation:** The method abstracts the complexities of
    accessing the trigger from the state machine\'s internal context,
    providing a simple, high-level interface.
4.  **Error Handling:** If the trigger instance is not of the specified
    type TTriggerCommand, the method will return null.

**Developer Notes**

- **Availability:** This method is only useful in the context of an
  active transition (OnEntry) or a guard evaluation. Calling it at other
  times will likely result in an exception or a null value.
- **Type Matching:** Ensure that the generic type TTriggerCommand passed
  to the method matches the type of the trigger that is expected to have
  caused the transition or is being evaluated.

================================_**GetCurrentResponseInfo() helper method documentation**_=====

This documentation describes the expected implementation and usage of
the protected GetCurrentResponseInfo() helper method within a state
class that inherits from BaseStateMachineState. This method retrieves
the BusConfig associated with the trigger that initiated the current
state machine action.

GetCurrentResponseInfo()

Retrieves the BusConfig of the originating service that sent the
trigger. This method is used to obtain the routing information necessary
to send a direct response back to the requestor using the StatePipe
service\'s **ResponseBus**.

**Summary**\
GetCurrentResponseInfo() is the counterpart to a request-based trigger.
It allows a state machine to extract the return address from an incoming
request. This is crucial for implementing a request-response pattern
where a state\'s action results in a specific, targeted message being
sent back to the original requestor, rather than being broadcast to all
subscribers via a pub/sub model.

**Signature**\
protected BusConfig GetCurrentResponseInfo()

**Return Value**

- BusConfig: An instance of BusConfig that contains the necessary
  routing information to send a response back to the requestor.

**Behavior**

1.  **Contextual Retrieval:** The method accesses the internal context
    of the state machine to find the BusConfig that was included with
    the incoming trigger command.
2.  **Encapsulation:** The method hides the complexity of how
    the BusConfig is attached to and retrieved from the trigger command.
    The state class simply calls GetCurrentResponseInfo() to get the
    necessary response information.
3.  **Error Handling:** If the trigger that initiated the action did not
    contain response information, this method will return null. The
    calling state should check for this possibility to
    avoid NullReferenceException errors.

**Developer Notes**

- **Request-Response Pattern:** This method is a key part of
  implementing a request-response communication pattern within a state
  machine, complementing the SendResponse() method.
- **Response Handling:** It is essential for the state to check
  if GetCurrentResponseInfo() returns a non-null value before attempting
  to send a response. This prevents unintended errors when handling
  triggers that do not expect a direct reply.
