**** PRELEASE *** 
(The docs and the associated classes are under construction) 


A proper binding extension should:
* detect %% patterns and index time and resolve them with the INameResolver
* detect {} patterns at runtime and resolve 
* behave consistently with patterns from the core bindings such as [Queue], [Table], and [Blob]. 
* cooperate with invoke and replay support from the Dashboard. 
* provide good error messages in case of binding failures. 
* have rules that are simple enough they can be documented. 

The SDK includes some helpers for creating IBindingProviders that abide here. 

When you declare your binding attribute, if you have properties that have %% or {} tokens in them, you can add the [AutoResolve] attribute to tell the sdk to automatically resolve these tokens. 

```csharp
        public class TestAttribute : Attribute
        {
            public TestAttribute(string path)
            {
                this.Path = path;
            }

            [AutoResolve]
            public string Path { get; private set; }
        }
```

In your configuration initialization method, you can then get a BindingFactory object that creates IBindingProviders based on certain patterns. 

```CSharp
        public class MyExtensionClient : IExtensionConfigProvider
        {
            public void Initialize(ExtensionConfigContext context)
            {
                var bindingFactory = context.Config.BindingFactory;

                // add here here..
        }

```

# Summary of binding rules

"TUser" -  refers to the type of the user's parameter we're binding to. 

Rule on BindingFactory | What
---| ---
BindToAsyncCollector<TAttribute, TMessage> | Bind to IAsyncCollector<TMessage>. Use IConverterManager to convert from TUser to TMessage
BindToGenericAsyncCollector | Bind to IAsyncCollector<TUser>. Does not use IConvereterManager. Instead, this users reflection to directly instantiate the AsyncCollector with TUser. 
BindToExactType<TAttribute,TUser> |  Bind to an exact type. For example, [Queue] can bind to 'CloudQueue'
BindToGenericItem<TAttribute> | Bind to any user type.  
AddFilter | Wrap an existing binding provider with a type check. 

A binding can compose multiple binding providers.  For example, [Queue] has several rules:
* BindToAsyncCollector<QueueAttribute, CloudQueueMessage> - the common case for emitting queue messages
* BindToExactType<QueueAttribute, CloudQueue> - bind specifically to the CloudQueue. 

# Examples of rules 

## "My binding sends messages"
If your binding binds to IAsyncCollector<TMessage> to send discrete messages  (like [Queue], [EventHub], [ServiceBus]  ) where TMessage is a static 'core' type (like CloudQueueMessage, EventData), then you can use this rule:

```csharp
bindingFactory.BindToAsyncCollector<TAttribute, TMessage>(Func<TAttribute, IAsyncCollector<TMessage>> buildFromAttribute);
```
The sdk will automatically resolve the attribute and invoke your function to get an IAsyncCollector. 
The SDK will also adapt a wide variety of user parameter's to your collector object. For example:

User Parameter Type | Becomes
--- | --- 
IAsyncCollector<T> x |  identity 
ICollector<T> x | sync wrapper around IAsyncCollector<T>
out TMessage item | ICollector<T> collector; collector.Add(item) ;
out TMessage[] array | ICollector<T> collector; foreach(var item in array) collector.Add(item);

This will also automatically apply converters registered with IConverterManager from the user's parameter type to TMessage. 
  

# The full binding hierarchy
Class | Task
--- | ---
IBindingProvider | Exists globally. Run once at indexing time. Returns an IBinding 
IBinding  | Exists per static parameter. 
IArgumentBinding | Exists per instance of a parameter. Pattern to help coalesce from a core type to the user parameter's specific type
IValueProvider | exists per instance of a parameter. Returns an object that is passed to the user's function. 

The rule-based approach is about providing shared implemenetations of IBindingProvider. However, extension authors can implement the entire hierarchy yourself if you need to full control. 