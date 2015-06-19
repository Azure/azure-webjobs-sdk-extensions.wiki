A **trigger binding** is a binding that listens for external events and causes a job function to be invoked when they occur. To understand how the binding fits into the larger binding process, see [The Binding Process](https://github.com/Azure/azure-webjobs-sdk-extensions/wiki/The-Binding-Process).

## Binding Provider

A factory pattern is used to create trigger bindings. An **ITriggerBindingProvider** is the factory and is used to create **ITriggerBinding** instances. Take a look at [TimerTriggerAttributeBindingProvider](https://github.com/Azure/azure-webjobs-sdk-extensions/blob/master/src/WebJobs.Extensions/Timers/Triggers/TimerTriggerAttributeBindingProvider.cs) as an example. It's **TryCreateAsync** method is called by the runtime for all job parameters, giving it a chance to return a binding. In general the implementation of **TryCreateAsync** will:

* inspect the ParameterInfo to see if it has the specific binding attribute applied to it (in this case TimerTriggerAttribute)
* if so, the provider constructs and returns an **ITriggerBinding** for the parameter

## Binding

An **ITriggerBinding** instance is what is used by the runtime bind process to do all the heavy lifting. It is responsible for:

* binding to a parameter for a particular function invocation (**BindAsync**). This includes performing any conversions required from the runtime parameter value to the trigger value type (in the case of TimerTrigger, converting to a TimerInfo). For example, this conversion process is used when a function is replayed/run from the Dashboard - the input from the Dashboard will be a string, and that string needs to be converted to the correct type. 
* creating listener factories for listening to the event source (**CreateListenerFactory**)
* returning the binding data contract the (via the **BindingDataContract** property) that the binding exposes. This is how the binding exposes binding parameters that can be used in binding expressions of other parameter attributes. A good example of this can be seen in [FileTriggerBinding](https://github.com/Azure/azure-webjobs-sdk-extensions/blob/master/src/WebJobs.Extensions/Files/Bindings/FileTriggerBinding.cs).  
* returning a **ParameterDescriptor** describing the trigger parameter. Among other things, the ParameterDescriptor is the mechanism used to integrate with the WebJobs SDK Dashboard - it can return **ParameterDisplayHints** which dictate how the parameter is shown in the Dashboard.
