### Overview
By using the **Microsoft.Azure.WebJobs.Extensions.WebHooks** prerelease package, you can write job functions that will be triggered by WebHook HTTP requests. Please see the [ReadMe](https://github.com/Azure/azure-webjobs-sdk-extensions/blob/master/README.md) for an overview of the WebHooks support. This page will walk you step by step through setting up a WebHook triggered WebJob.

**Note:** WebHook support remains in beta because the security model isn't finalized. In the steps below, you'll see that the hook URLs use **basic auth** (i.e. your publishing credentials). This is required because WebJobs run behind the SCM endpoint of Azure WebApps. This is OK for some limited scenarios, and is the same way Azure Scheduler jobs work currently with WebJobs. You should only use such a URL in a service you completely trust/own.

Once you've pulled the WebHooks extension package into your project, modify your startup code to call "UseWebHooks" to load the extension:

```csharp
var config = new JobHostConfiguration();
config.Tracing.ConsoleLevel = TraceLevel.Verbose;

config.UseWebHooks();

var host = new JobHost(config);
host.RunAndBlock();
```

### GitHub WebHook
Let's write a WebHook function that will be triggered whenever new GitHub issues are created or new comments are added. Add the following function to your project:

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

That's it. Now start up your project in debug mode, setting a breakpoint in the function. On startup, in the console output you'll see the JobHost is listening on localhost port 65000. Now use [PostMan](http://www.getpostman.com) or another client to send a POST request to **http://localhost:65000/github/issues** to trigger the job using the following body:

```javascript
{ 
  "action": "created",
  "issue": {
    "title": "Test comment"
  }
}
```

Your function should be invoked. Now that you've tested this locally, you can **deploy to Azure** and actually hook GitHub up to your function. Note that when you deploy this to Azure, the SDK will automatically ensure that a valid port is used. When running locally the port is defaulted to 65000, but you can override that in your call to `config.UseWebHooks`.

To hook this up to GitHub:

1. go to a repository you own and go into the WebHooks configuration section of your repo (i.e. navigate to "settings/hooks")
2. add a new WebHook
3. set the URL to **https://{uid}:{pwd}@{yoursite}.scm.azurewebsites.net/api/continuouswebjobs/{jobname}/passthrough/github/issues**. See the [ReadMe](https://github.com/Azure/azure-webjobs-sdk-extensions/blob/master/README.md) for details instructions on constructing this link
4. leave the secret blank for now (well set that up later)
5. select the "Let me select individual events" radio button
6. select "Issues" and "Issue comment"
7. save the WebHook

At this point, assuming your WebJob is up and running, whenever you add new issues/comments in your repo, your job function will be invoked! You can verify the invocations by going to the Dashboard (e.g. https://{yoursite}.scm.azurewebsites.net/azurejobs/#/functions).

At this point, the WebHook is only using **basic auth** for request authentication. That might be good enough for many scenarios. However, the WebHooks extension also includes support for the [ASP.NET WebHooks SDK](http://blogs.msdn.com/b/webdev/archive/2015/09/04/introducing-microsoft-asp-net-webhooks-preview.aspx) which you can use to do provider specific WebHook authentication. First, pull in the **Microsoft.AspNet.WebHooks.Receivers.GitHub** prerelease nuget package. Then modify your startup code to use the **GitHubWebHookReceiver**:

```csharp
var config = new JobHostConfiguration();
config.Tracing.ConsoleLevel = TraceLevel.Verbose;

var webHooksConfig = new WebHooksConfiguration();
webHooksConfig.UseReceiver<GitHubWebHookReceiver>();
config.UseWebHooks(webHooksConfig);

var host = new JobHost(config);
host.RunAndBlock();
```

Finally, add the app setting that specifies the **shared secret** that will be used for authentication (you should form your own secret value - make sure it is random and at least 16 characters long):

```xml
  <appSettings>
    <add key="MS_WebHookReceiverSecret_GitHub" 
         value="Issues=15434a869b654389e89b8351e" />
  </appSettings>
```

Plug this same secret value into your GitHub WebHook (in the GitHub WebHooks UI). In the example above, "Issues=" is a prefix that identifies the event type; the value to plug in to GitHub is that part _after_ that prefix. GitHub will now use this secret to compute a hash of your request bodies, and will send that hash along via authentication headers. The **GitHubWebHookReceiver** we registered above will validate those headers before invoking your function. Try adding some issue comments again - you'll see your function is invoked.

**Note**: that when running locally, to invoke your function on localhost, you'll now need to specify these same headers, or you'll get authentication errors. You can copy the headers from the GitHub WebHook request history for your WebHook, and add them to PostMan to issue your own local requests. You'll also need to make sure the **sha1** hash value of the **X-Hub-Signature** header matches the POST body you're testing with. You can use a hash generator tool like [freeformatter.com](http://www.freeformatter.com/hmac-generator.html) to generate correct hashes for your test bodies.

### IFTTT WebHook ("If This Then That")
In addition to being able to wire your WebHobs up directly to various providers, you can also use services like [IFTTT](http://ifttt.com). IFTTT supports a **huge** number of event sources that you can trigger on. As an example, we'll walk through creating a WebJob that will be triggered by IFTTT whenever you bookmark an article online using [Pocket](http://getpocket.com/).

1. First, create an [IFTTT](http://ifttt.com) account (they have a free mode), and also a free [Pocket](http://getpocket.com/) account
2. You'll also want to install the Pocket browser extension. If you're using Chrome, here's an [install link](https://chrome.google.com/webstore/detail/save-to-pocket/niloccemoadcdkdjlinkgdfekeahmflj)
3. Next, go to "My Recipes" in IFTTT, and click "Create Recipe"
4. Choose **"Pocket"** as the "This" trigger channel, select the "Any new item" event and create the trigger
5. Now configure the "That" action by choosing the **"Maker"** channel
6. Select "Make web request" as the action
7. Enter in the WebJobs WebHook URL (as you learned above), and have the job route end in **"pocket/newarticle"**. We'll create the corresponding WebJob soon.
8. Finish the request properties by choosing Method=POST and Content-Type=application/json.
9. In the Body editor, create a valid JSON document using the builder. Example below. 

```javascript
{ 
  "Title": "{{Title}}",
  "Url": "{{Url}}",
  "Excerpt": "{{Excerpt}}" 
}
```

Now that we have IFTTT configured, we need to create the WebJob. Add the following job function to your project (binding to a custom POCO type):

```csharp
public class Pocket
{
    public static void NewArticle(
        [WebHookTrigger] Article article, TraceWriter trace)
    {
        trace.Info(string.Format("New Article added! ('{0}')", article.Title));
    }
}

public class Article
{
    public string Title { get; set; }
    public string Url { get; set; }
    public string Excerpt { get; set; }
}
```

You can test your function locally by running your job and making a **POST** request to **http://localhost:65000/pocket/newarticle** passing test JSON:

```javascript
{ 
  "Title": "WebHook Triggered WebJobs are Cool!",
  "Url": "http://awesomestuff.com/azure/webjobs",
  "Excerpt": "You really need to check this out..." 
}
```

After you've deployed your new job to Azure, open your browser of choice where you've installed the Pocket browser extension, browse to an interesting page on the internet, and bookmark it using Pocket (click the little Pocket chevron button). In free mode, IFTTT will only poll pocket once every 15 minutes, so to get the trigger to happen now, click the **"Check Now"** button on your recipe. You should see your job invocation in the WebJobs Dashboard in a couple seconds :)

You now know all you need to hook your WebJobs up to the any of the **200+** trigger channels IFTTT supports. The possibilities are endless!

### General HTTP WebJob Invocation
In addition to being able to trigger functions that you have explicitly annotated with the **WebHookTriggerAttribute**, you can also use HTTP requests to invoke other non WebHook attributed job functions. If a request comes in that doesn't map to a WebHook function but the route matches another function based on the {ClassName}/{MethodName} route convention, that function will be invoked. This might be useful in automation scenarios for example. Think of this as a remote way to invoke a job as you would imperatively using the **JobHost.CallAsync** APIs. For example, say you have the following job function that accepts some input and writes a new Blob:

```csharp
public class Functions
{
    [NoAutomaticTrigger]
    public static void BlobIt(string input, IBinder binder)
    {
        dynamic d = JObject.Parse(input);

        string blobPath = string.Format("test/{0}", d.id);
        TextWriter writer = binder.Bind<TextWriter>(new BlobAttribute(blobPath));
        writer.WriteLine(d.data);
    }
}
```
You can invoke this job imperatively using JobHost like so:
```csharp
JObject input = new JObject {
    { "id", "1234" },
    { "data", "Test Data" }
};
var method = typeof(Functions).GetMethod("BlobIt");
host.Call(method, new { input = input.ToString() });
```
To do the same thing via an **HTTP request**, simply make a POST request using the WebHook URL format (e.g. to route **functions/blobit**, with the JSON body of the request fulfilling the input requirements of the function, e.g.

```javascript
{ 
  "input": {
    "id": "1234",
    "data": "Test Data"
    }
}
```

Any job function that you can invoke locally via the JobHost.CallAsync APIs you can invoke in this manner remotely, including normal QueueTrigger jobs, etc.