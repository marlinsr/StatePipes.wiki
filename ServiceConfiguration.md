ServiceConfiguration Class

Summary

ServiceConfiguration is a Plain Old CLR Object (POCO) used to
encapsulate the communication settings for a StatePipes service
instance. It is designed to work seamlessly with the .NET Options
pattern, allowing for configuration via appsettings.json or other
configuration providers. 

Declaration

csharp

*public* **class* *ServiceConfiguration**

Use code with caution.

Properties

**Property Name:** AssemblyName

**Type:** string

**Description:** The name of the class library (.dll) containing
the core components of the StatePipes service. This assembly is expected
to contain the state machine definition and
the ContainerSetupClassLibraryTypeFullName for application-level
dependency injection setup utilizing Autofac.

**Property Name:** ContainerSetupClassLibraryTypeFullName

**Type:** string

**Description:** The full name of the type that contains the
Autofac module or setup logic for the application\'s dependency
injection. This type is used to dynamically configure the service\'s
dependency injection container at startup.

**Property Name:** BusConfig

**Type:** BusConfig

**Description:** An object containing the configuration
necessary to set up a connection with RabbitMQ. This includes the
details for establishing all required exchanges and queues for the
command bus, event bus, and response bus.

**Property Name:** ProxyConfigurations

**Type:** IEnumerable\<ProxyConfiguration\>

**Description:** A collection of configurations that provide
the StatePipesProxyFactory with the information needed at
startup to compose a list of StatePipesProxy objects. Each
proxy object is used to communicate with an
external StatePipes service.****

**Property Name:** ProxySubstitutions

**Type:** IEnumerable\<ProxySubstitution\>

**Description:**  An advanced feature used when hosting an
external StatePipes service in-process alongside
the main service instance. This property allows for the declaration of a
substitute instance to be used by
the StatePipesProxyFactory instead of creating a message bus
proxy. This prevents the instantiation of multiple, semantically
identical service instances when not desired.****

**Property Name:** Args

**Type:** ServiceArgs

**Description:** A dictionary containing pre-configured
arguments. Arguments should be in a name=value format
without spaces. At runtime command line arguments will be merged
with pre-configured arguments, and some standard argument names
are defined as constants in the
StatePipes/ProcessLevelServices/ServiceArgs.cs file.
