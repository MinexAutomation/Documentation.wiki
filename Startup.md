If you subscribe to the [[Dependency Injection]] philosophy of software architecture, you can extend further by using the *Startup* philosophy of software architecture.

Namely startup has the steps:

1. Configuration of configuration - Adding all desired configuration sections to a configuration object.
2. Configuration of services collection - Adding all desired service types to the service collection.
3. Configuration of services - For singleton services (of which there are many important ones!), the actual service instances themselves can be configured.

These three steps are universal across all application types! Whether it is a script using a configured service provider instance, a console application-as-a-service where the program is itself a service managed by a generic host, a web application, or database context provider used in Entity Framework Core, in all cases the configuration of a configuration, then a services collection, and then individual services can be used.


## Configuration of Non-Singleton Service Instances

While configuration of singleton service instances fits directly into the three-phase startup structure, what about configuration of scoped, or transient service instances?

This is done using factory methods on the dependency injection container. These methods can be added as extension methods the same way as the service collection configuration methods can, or as singleton service configuration methods can.

There is no downside of factory methods, they appear as a line in the startup script, just like all the other extension methods!


# IServiceBuilder

The IServiceBuilder interface allows configuration of configuration, services collection, and services.

The IServiceBuilder<out TService> interface extends IServiceBuilder and allows the IServiceBuilder instance to build the service.



# IWebServiceBuilder

