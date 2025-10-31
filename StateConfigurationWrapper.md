Documentation for StatePipes.StateMachine.StateConfigurationWrapper

The StateConfigurationWrapper\<TState, TTrigger, TContext\> class
in StatePipes is a generic wrapper that encapsulates
a Stateless.StateConfiguration\<TState, TTrigger\> instance. It provides
a fluent API for configuring state transitions and behaviors within
the StatePipes ecosystem, with most methods acting as a direct
pass-through to the corresponding method in Stateless. 

This class extends the capabilities of the core Stateless configuration
by integrating with StatePipes\'s shared context, ensuring that all
state-related operations are aware of the current pipeline and data. For
more details on the underlying Stateless behavior, refer to the
Stateless GitHub repository. 

**Additional StatePipes-specific methods**

_**MoveToState**_

StateConfigurationWrapper\<TState, TTrigger, TContext\>
MoveToState(TState substate)

- **Purpose**: Configures an automatic transition to a substate upon
  entry.
- **Description**: This method sets up an immediate, internal transition
  to a specific substate as soon as the state machine enters the parent
  state. This is useful for superstates that act as containers or entry
  points to a series of more granular substates. Internally, this is
  implemented by calling InitialTransition on the
  encapsulated Stateless.StateConfiguration.
- **Returns**: The current StateConfigurationWrapper instance, enabling
  further method chaining.

**Pass-through methods**

The following methods in StateConfigurationWrapper are direct
pass-throughs to the similarly named methods
on Stateless.StateConfiguration. The wrapper\'s primary role is to
provide a consistent and context-aware fluent configuration experience. 

_**OnEntry**_

StateConfigurationWrapper\<TState, TTrigger, TContext\>
OnEntry(Func\<TContext, Task\> entryAction)\
StateConfigurationWrapper\<TState, TTrigger, TContext\>
OnEntry(Func\<TContext, Task\> entryAction, string description)

- **Purpose**: Configures an action to run when the state is entered.
- **Description**: Registers an asynchronous action to be performed
  whenever the state machine transitions into the configured state. The
  action receives the StatePipes context as an argument, allowing it to
  interact with the current pipeline data.
- **Returns**: The current StateConfigurationWrapper instance, enabling
  further method chaining. 

_**OnExit**_

StateConfigurationWrapper\<TState, TTrigger, TContext\>
OnExit(Func\<TContext, Task\> exitAction)\
StateConfigurationWrapper\<TState, TTrigger, TContext\>
OnExit(Func\<TContext, Task\> exitAction, string description)

- **Purpose**: Configures an action to run when the state is exited.
- **Description**: Registers an asynchronous action to be performed
  whenever the state machine transitions out of the configured state.
  The action receives the StatePipes context as an argument.
- **Returns**: The current StateConfigurationWrapper instance. 

_**Permit**_

StateConfigurationWrapper\<TState, TTrigger, TContext\> Permit(TTrigger
trigger, TState destinationState)

- **Purpose**: Configures a transition to a new state.
- **Description**: Permits the state machine to transition from the
  current state to the destinationState when the specified trigger is
  fired.
- **Returns**: The current StateConfigurationWrapper instance, enabling
  further method chaining. 

_**PermitReentry**_

StateConfigurationWrapper\<TState, TTrigger, TContext\>
PermitReentry(TTrigger trigger)

- **Purpose**: Configures a transition back to the current state.
- **Description**: Allows the state machine to re-enter its current
  state when the trigger is fired. This will cause the OnExit action of
  the current state and the OnEntry action to be executed.
- **Returns**: The current StateConfigurationWrapper instance. 

_**PermitIf**_

StateConfigurationWrapper\<TState, TTrigger, TContext\>
PermitIf(TTrigger trigger, TState destinationState, Func\<TContext,
bool\> guard)

- **Purpose**: Configures a conditional transition to a new state.
- **Description**: Permits a transition to the destinationState only if
  the provided guard function, which has access to
  the StatePipes context, evaluates to true.
- **Returns**: The current StateConfigurationWrapper instance. 

_**Ignore**_

StateConfigurationWrapper\<TState, TTrigger, TContext\> Ignore(TTrigger
trigger)

- **Purpose**: Prevents a trigger from causing a state transition.
- **Description**: Configures the state machine to ignore the
  specified trigger when in the current state. No exception will be
  thrown, and no transition will occur.
- **Returns**: The current StateConfigurationWrapper instance. 

_**IgnoreIf**_

StateConfigurationWrapper\<TState, TTrigger, TContext\>
IgnoreIf(TTrigger trigger, Func\<TContext, bool\> guard)

- **Purpose**: Configures a conditional trigger to be ignored.
- **Description**: Causes the specified trigger to be ignored if the
  provided guard function, which has access to the StatePipes context,
  evaluates to true.
- **Returns**: The current StateConfigurationWrapper instance. 

_**SubstateOf**_

StateConfigurationWrapper\<TState, TTrigger, TContext\>
SubstateOf(TState superstate)

- **Purpose**: Establishes a hierarchical state relationship.
- **Description**: Configures the current state as a substate of
  a superstate. The substate will inherit all the transitions and
  behaviors configured for the superstate.
- **Returns**: The current StateConfigurationWrapper instance. 

_**RegisterEvent**_

StateConfigurationWrapper\<TState, TTrigger, TContext\>
RegisterEvent\<TEvent\>()

- **Purpose**: Documents the events that are published by the state.
- **Description**: Displays the events that are published by each state
  on the state machine diagram, so that in conjunction with auto-
  generated proxies you can trace operations through connected state
  machines from disparate code bases.
- **Returns**: The current StateConfigurationWrapper instance. 
