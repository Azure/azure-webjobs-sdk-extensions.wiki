To understand how bindings work, it helps to understand at a high level the binding both at startup, as well as at runtime.

### Startup Binding

* on JobHost startup, in addition to registering it's own built-in binding providers, and will also register any extension binding providers it finds in the IExtensionRegistry.
* the host reflects to find all job functions defined in referenced assemblies.
* For each job function and for each ParameterInfo of the function's parameters, the host will give all registered binding providers a chance to bind to the parameter (via the ITriggerBindingProvider/IBindingProvider interface). The provider to return a binding wins. 
* Once all functions have been bound, the host creates internal representations for each job function, tying together the bindings, as well as all the details required to invoke the function at runtime
* For any trigger bindings, the ITriggerBinding is called upon to return an IListenerFactory for the binding. The host then creates and starts all the listeners (e.g. for a QueueTrigger, the listener is now polling the queue for messages).

### Runtime Binding

* 