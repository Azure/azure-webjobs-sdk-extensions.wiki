By using the **Microsoft.Azure.WebJobs.Extensions.WebHooks** prerelease package, you can write job functions that will be triggered by WebHook HTTP requests. Since this functionality is still prerelease, it is recommended that you install the latest builds from our [myget.org Nightlies Nuget feed](https://github.com/Azure/azure-webjobs-sdk/wiki/%22Nightly%22-Builds).

Once you've pulled the WebHooks extension package into your project, add a call to "UseWebHooks" to load the extension:

```csharp
var config = new JobHostConfiguration();
config.Tracing.ConsoleLevel = TraceLevel.Verbose;

config.UseWebHooks();

var host = new JobHost(config);
host.RunAndBlock();
```

Now, we'll write a WebHook function that we'll configure to work with GitHub. Add the following function to your project:

```csharp
public class GitHub
{
    public static void Issues([WebHookTrigger] string body, TraceWriter trace)
    {
        dynamic issueEvent = JObject.Parse(body);

        trace.Info(string.Format("GitHub WebHook invoked! ('{0}', '{1}')",
            issueEvent.issue.title, issueEvent.action));
    }
}
```

That's it. Now start up your project in debug mode, setting a breakpoint in the function. On startup, in the console output you'll see the JobHost is listening on localhost port 65000. Now use [PostMan](http://www.getpostman.com) to send a POST request to **http://localhost:65000/github/issues** to trigger the job using the following body:

```javascript
{ 
  "action": "created",
  "issue": {
    "title": "Test comment"
  }
}
```

Your function should be invoked. Now that you've tested this locally, you can deploy to Azure and actually hook GitHub up to your function. Note that when you deploy this to Azure, the SDK will automatically ensure that a valid port is used.

To hook this up to GitHub:

1. go to a repository you own and go into the WebHooks configuration section of your repo (e.g. navigate to "settings/hooks")
2. add a new WebHook
3. set the URL to **https://${uid}:{pwd}@{yoursite}.scm.azurewebsites.net/api/continuouswebjobs/{jobname}/passthrough/github/issues**. See the [ReadMe](https://github.com/Azure/azure-webjobs-sdk-extensions/blob/master/README.md) for details instructions on constructing this link.
4. leave the secret blank for now (well set that later in this walkthrough)
5. select the "Let me select individual events" radio button
6. select "issues" and "issue comments"
7. save the WebHook

At this point, assuming your WebJob is up and running, whenever you add new issues/comments in your repo, your job function will be invoked! You can verify the invocations by going to the Dashboard (e.g. https://{yoursite}.scm.azurewebsites.net/azurejobs/#/functions).
