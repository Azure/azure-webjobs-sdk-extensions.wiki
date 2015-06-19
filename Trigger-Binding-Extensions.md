A **trigger binding** is a binding that listens for external events and causes a job function to be invoked when they occur. To understand how the binding fits into the larger binding process, see [The Binding Process](https://github.com/Azure/azure-webjobs-sdk-extensions/wiki/The-Binding-Process).

## Binding Provider

A factory pattern is used to create trigger bindings. An **ITriggerBindingProvider** is the factory and is used to create **ITriggerBinding** instances. Take a look at [TimerTriggerAttributeBindingProvider](https://github.com/Azure/azure-webjobs-sdk-extensions/blob/master/src/WebJobs.Extensions/Timers/Triggers/TimerTriggerAttributeBindingProvider.cs) as an example. It's **TryCreateAsync** method is called by the runtime for all job parameters, giving it a chance to return a binding. In general the implementation of **TryCreateAsync** will:

* inspect the ParameterInfo to see if it has the specific binding attribute applied to it (in this case TimerTriggerAttribute)
* if so, the provider constructs and returns an **ITriggerBinding** for the parameter

## Binding

An **ITriggerBinding** instance is what is used by the runtime bind process to do all the heavy lifting. It implements the following methods.

### BindAsync

This method is responsible for binding to a parameter for a particular function invocation. This includes performing any conversions required from the runtime parameter value to the trigger value type (in the case of TimerTrigger, converting to a TimerInfo). For example, this conversion process is used when a function is replayed/run from the Dashboard - the input from the Dashboard will be a string, and that string needs to be converted to the correct type.

### CreateListenerFactory

The runtime will call this method to get the listener factory used to return listeners for the trigger event source.

### BindingDataContract

This property returns the the binding data contract the that the binding exposes. This is how the binding exposes binding parameters that can be used in binding expressions of other parameter attributes. A good example of this can be seen in [FileTriggerBinding](https://github.com/Azure/azure-webjobs-sdk-extensions/blob/master/src/WebJobs.Extensions/Files/Bindings/FileTriggerBinding.cs). Consider the following job function:

    public static void ImportFile(
        [FileTrigger(@"import\{name}", "*.dat", autoDelete: true)] FileStream file,
        [Blob(@"processed/{name}")] CloudBlockBlob output,
        string name)
        {
            ...
        }

The binding data contract will capture and include the "name" value from the "import\{name}" binding expression. That value will then be available to the bind process of other parameters, in this case both to the BlobAttribute as well as the "string name" parameter. At runtime the actual file name that caused the trigger to fire will be flowed to all these other bindings using this contract.

### ToParameterDescriptor

This method is responsible for returning a **ParameterDescriptor** describing the trigger parameter. Among other things, the ParameterDescriptor is the mechanism used to integrate with the WebJobs SDK Dashboard - it can return **ParameterDisplayHints** which dictate how the parameter is shown in the Dashboard.