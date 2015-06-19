Binding extensions register themselves with the **JobHostConfiguration** by getting the **IExtensionRegistry** service instance from the configuration (**JobHostConfiguration** is an **IServiceProvider**), and using that interface to register an **IExtensionConfigProvider** instance which is the entry point for allowing the extension to participate in the **JobHost** configuration process. The runtime will call the **IExtensionProvider** at the right time during startup to allow it to register it's binding extensions.

Let's look at the TimerTrigger extension in this repository as an example to hopefully clarify things. This extension can be used by applications by pulling in the Extensions nuget package and adding a single line to their job host startup code:

    JobHostConfiguration config = new JobHostConfiguration();
    **config.UseTimers();**
    JobHost host = new JobHost(config);
    host.RunAndBlock();

Binding extensions register themselves using an extension method pattern. **UseTimers** is an extension method on JobHostConfiguration. 