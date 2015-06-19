A **trigger binding** is a binding that listens for external events and causes a job function to be invoked when they occur. To understand how the binding fits into the larger binding process, see [The Binding Process](https://github.com/Azure/azure-webjobs-sdk-extensions/wiki/The-Binding-Process).

A factory pattern is used to create trigger bindings. An **ITriggerBindingProvider** is the factory and is used to create **ITriggerBinding** instances. Let's look at the TimerTrigger as an example:

