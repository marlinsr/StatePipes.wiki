TaskWrapper\<T\> Abstract Class

Summary

TaskWrapper\<T\> is an abstract class that implements a
producer-consumer pattern for processing messages of type T on a
dedicated, long-running background task. It provides a thread-safe
queuing mechanism and manages the lifecycle of the consumer task. The
specific logic for message processing is defined in the DoWork method of
a derived class. 

Declaration

csharp

_**public abstract class TaskWrapper\<T\>**_

Type Parameters

- ********T********: The type of the messages to be processed by the
  background task. 

Methods

**Method Name:** void Queue(T obj, int signalHighWaterMark = 1)

**Description:** Adds a message of type T to the
internal ConcurrentQueue\<T\>. This method also controls when to signal
the consumer task that there is work to do. By
setting signalHighWaterMark to a value greater than 1, you can batch up
messages and reduce the overhead of signaling, which can improve
performance in high-throughput scenarios.

**Method Name:** void StartLongRunning()

**Description:** Initiates the long-running consumer task. This task will
continuously monitor the queue for messages and pass them to
the DoWork method for processing.

**Method Name:** void Cancel()

**Description:** Signals the consumer task to stop processing by canceling
the CancellationToken provided in the constructor. This method initiates
the shutdown process and waits for up to one second for the consumer
task to acknowledge the cancellation before moving on. This does not
guarantee that the queue is empty before returning.

Abstract Methods

**Method Name:** protected abstract void DoWork()

**Description:** This method must be implemented by derived classes. It
is responsible for providing the repeating loop that gets messages off
the internal ConcurrentQueue\<T\>. It is also the implementer\'s
responsibility to cooperatively check for cancellation by calling
the PerformCancellation helper method, which will check if the
cancellation token has a cancellation requested \[2.1\]. Implementers
can use the other protected helper methods
(GetNext, GetAll, WaitGetNext, or WaitGetAll) to retrieve messages for
processing.

Protected Helper Methods (Available to derived classes)

**Method Name:** void PerformCancellation()

**Description:** A helper method that throws
an OperationCanceledException if a cancellation has been requested on
the CancellationToken. This method should be called periodically within
the DoWork loop to ensure that the task can be gracefully canceled.

**Method Name:** T? GetNext()

**Description:** Retrieves the next message from the queue without blocking.
Returns null if the queue is empty.

**Method Name:** Ienumerable\<T\>? GetAll()

**Description:** Retrieves all currently available messages from the queue
without blocking. Returns null if the queue is empty.

**Method Name:** T? WaitGetNext(int timeoutMilliseconds)

**Description:** Retrieves the next message from the queue, blocking until
one is available or the CancellationToken is signaled or timeout has
been reached. Throws OperationCanceledException if cancellation is
requested.

**Method Name:** List\<T\>? WaitGetAll(int timeoutMilliseconds)

**Description:** Retrieves all messages from the queue, blocking until at
least one message is available, the CancellationToken is signaled, or
timeout has been reached. Throws OperationCanceledException if
cancellation is requested.

Remarks

- **Implementer Responsibility**: The primary responsibility of the
  derived class is to implement the DoWork method with a processing
  loop. The loop should call one of the provided helper methods to
  retrieve messages from the queue and should
  call PerformCancellation to handle cooperative cancellation.
- **Producer-Consumer Pattern**: This class implements a
  producer-consumer pattern. One or more threads can queue messages,
  while a single, dedicated background task consumes them sequentially
  within the DoWork loop.
- **Decoupling**: This design decouples the message production (e.g.,
  from business logic) from the message consumption logic, making the
  system more modular, resilient, and testable.
- **Inheritance Requirement**: Any class inheriting
  from TaskWrapper\<T\> must provide a concrete implementation for
  the DoWork method. 
- Responses to StateMachine: To communicate back to the statemachine the
  concrete implementation of this class should have a constructor that
  takes in IStatePipesService and is used to send triggers back to the
  statemachine utilizing the SendCommand method. The concrete
  implementation should registered and started in DefaultSetup.cs
  Register and Build methods respectively.

