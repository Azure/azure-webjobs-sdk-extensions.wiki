As summarized in the [readme}(https://github.com/Azure/azure-webjobs-sdk-extensions/blob/master/README.md) you can apply the **ErrorTrigger** attribute to functions so they will be automatically invoked when errors pass certain thresholds. For example:

```csharp
public static void ErrorMonitor(
    [ErrorTrigger("0:30:00", 10, Throttle = "1:00:00")] TraceFilter filter)
{
    // send Text notification using IFTTT
    string body = string.Format("{{ \"value1\": \"{0}\" }}", filter.Message);
    HttpRequestMessage request = new HttpRequestMessage(HttpMethod.Post, WebNotificationUri)
    {
        Content = new StringContent(body, Encoding.UTF8, "application/json")
    };
    HttpClient.SendAsync(request);
}
```

That function shows code that uses [IFTTT](https://ifttt.com) to send a text message alert to a mobile phone. Below we'll walk through the details of setting that up end to end.