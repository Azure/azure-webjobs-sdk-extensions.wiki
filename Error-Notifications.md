As summarized in the [readme}(https://github.com/Azure/azure-webjobs-sdk-extensions/blob/master/README.md) you can apply the **ErrorTrigger** attribute to functions so they will be automatically invoked when errors pass certain thresholds. For example:

```csharp
public static void ErrorMonitor(
    [ErrorTrigger("0:30:00", 10, Throttle = "1:00:00")] TraceFilter filter)
{
    // send Text notification using IFTTT
    string body = string.Format("{{ \"value1\": \"{0}\" }}", filter.Message);
    var request = new HttpRequestMessage(HttpMethod.Post, WebNotificationUri)
    {
        Content = new StringContent(body, Encoding.UTF8, "application/json")
    };
    HttpClient.SendAsync(request);
}
```

That function shows code that uses [IFTTT](https://ifttt.com) to send a text message alert to a mobile phone. Below we'll walk through the details of setting that up end to end.

### IFTTT Event Notifications
You can use the [IFTTT Maker Channel](http://ifttt.com/maker) for receiving external events via HTTP POST. That's what the above function does - when the error trigger fires, it sends a simple POST request to IFTTT, to an event that was previously configured. The beauty of this is that once you set the event up, you can use IFTTT to configure the action to be whatever you want, choosing from their vast array of channels. For example you can send a Text message, Email, make a Phone call, etc. We'll now walk through the simple steps required to set up an SMS text alert.

1. In IFTTT create a **New Recipe**
2. For the "This" trigger channel, choose "Maker"
3. Configure the Maker trigger by selecting "Receive a web request"
4. Choose an appropriate event name, e.g. "WebJobErrors"
5. Configure the "That" action by choosing "SMS"
6. Set the message body to template ""
