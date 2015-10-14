### Event Notifications

As summarized in the [readme](https://github.com/Azure/azure-webjobs-sdk-extensions/blob/master/README.md) you can apply the **ErrorTrigger** attribute to functions so they will be automatically invoked when errors pass certain thresholds. For example:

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

That function shows code that uses [IFTTT](https://ifttt.com) to send a **text message alert** to a mobile phone. Below we'll walk through the details of setting that up end to end. We'll also look at a few ways to send email notifications.

### IFTTT Event Notifications
You can use the [IFTTT Maker Channel](http://ifttt.com/maker) for receiving external events via HTTP POST. That's what the above function does - when the error trigger fires, it sends a simple POST request to IFTTT, to an event trigger that was previously configured. The beauty of this is that once you set the event up, you can use IFTTT to configure the action to be whatever you want, choosing from their vast array of channels. For example you can send a **text** message, **email**, make a **phone** call, etc. We'll now walk through the simple steps required to set up an SMS text alert.

1. In IFTTT create a **New Recipe**
2. For the "This" trigger channel, choose "**Maker**"
3. Configure the Maker trigger by selecting "**Receive a web request**"
4. Choose an appropriate event name, e.g. "WebJobErrors"
5. Configure the "That" action by choosing "SMS" and entering the mobile number to message
6. Set the message body to template "**WebJob Error Notification {{Value1}}**". The "Value1" ingredient comes from the IFTTT dictated format for HTTP request triggers. We'll send a JSON property "Value1" in our payload, and IFTTT will fill in the template. 

Let's test the event. If you go to the [IFTTT Maker Channel](http://ifttt.com/maker) and select "How to trigger events", it will take you to a **test page** where you can enter your event info in the browser and trigger the event. Let's do this now:

1. In the browser, click the `{event}` field and change it to our event name above **WebJobErrors**.
2. In the JSON body edit box for `value1` enter a test value "**The back-end is on fire!**"
3. Hit the "**Test it**" button - you should receive a text message in a couple seconds :)
4. Copy the full trigger URL for the event you just tested, since we'll need to add it as an app setting to your WebJob. The URL looks like this: `https://maker.ifttt.com/trigger/{event}/with/key/{key}`

That's it. Now that IFTTT is configured, add the IFTTT event URL as an app setting using whatever key you want. In your WebJob code load it however you wish, and use it for the "WebNotificationUri" value in the sample error function above.

### Email Notifications
You can use whatever mail client you want to send an email notification. One simple way is to use the **SendGrid extension binding** that is part of this library. An example use of SendGrid can be seen in the [extensions sample here](http://github.com/Azure/azure-webjobs-sdk-extensions/blob/master/src/ExtensionsSample/Program.cs#L83). You can also use the SendGrid binder as part of your error handler function to simplify sending an email. Here's an example that sends a detailed alert email:

```csharp
public static void ErrorMonitor(
    [ErrorTrigger("0:30:00", 10, Throttle = "1:00:00") TraceFilter filter,
    [SendGrid] SendGridMessage message)
{
    StringBuilder builder = new StringBuilder();
    builder.AppendLine(filter.Message);
    builder.AppendLine();
    foreach (TraceEvent traceEvent in filter.Traces.Reverse().Take(5))
    {
        builder.AppendLine(traceEvent.ToString());
        builder.AppendLine();
    }

    message.Subject = "WebJobs Error Alert";
    message.Text = builder.ToString();
}
```

The SendGrid binding will send the email when the error handler completes. This example sends the email **directly** to SendGrid without involving any "middle-man". You could also use IFTTT as detailed above which would allow you to use any IFTTT supported mail service. For example if you prefer to use [MailChimp](http://mailchimp.com/) or some other service that doesn't have a first class WebJobs SDK support, you can go that route.