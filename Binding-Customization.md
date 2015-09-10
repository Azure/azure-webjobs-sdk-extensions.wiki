In addition to being able to write completely new binding types, existing bindings can choose to make themselves customizable by loading binding extensions and using them as part of their bind process.

The Sample.Extension project in this repo shows an example of this. In [SampleTableBindingExtension.cs](https://github.com/Azure/azure-webjobs-sdk-extensions/blob/master/src/Sample.Extension/SampleTableBindingExtension.cs) it defines a binding extension that enables the built in Table attribute to bind to a new type `Table<T>`. For example:

```csharp
    public static void CustomBinding([Table("sampletable")] Table<Person> table)
    {
        Person entity = new Person()
        {
            Name = "Sample"
        };
        table.Add(entity);
        table.Delete(entity);
    }
```

Any binding can follow this same approach to make themselves customizable. This custom binding extension is [registered here](https://github.com/Azure/azure-webjobs-sdk-extensions/blob/master/src/Sample.Extension/SampleJobHostConfigurationExtensions.cs#L45). To load such extensions, a binding will query the extension registry for extensions, and call them as part of its bind process. You can see how TableAttributeBindingProvider does this in the core SDK [here](https://github.com/Azure/azure-webjobs-sdk/blob/master/src/Microsoft.Azure.WebJobs.Host/Tables/TableArgumentBindingExtensionProvider.cs) where it loads any `IArgumentBindingProvider<ITableArgumentBinding>` instances registered and uses them.