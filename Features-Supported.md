
The `TestablePage` provides a number of ways that you can interact with your web application to be able to verify functionality.

### Mock HttpContextBase

The TestablePage provides an overridden Context property that inherits from HttpContextBase.  That makes the Context of the page mockable and allows the property to be set.  If the context is not set when it is requested, this property will return an HttpContextWrapper around the context of the current request.

Additionally, the Request, Response, and Session properties of the TestablePage have been replaced with wrapper properties that delegate to the Context.Request, Context.Response, and Context.Session properties.  This behavior allows you to provide a mock implementation of these objects in the Context and the rest of the page will consume this content.

### Fire page events

Web Forms code is typically written as modifications or additions to the four standard Page events: `Init`, `Load`, `PreRender` and `Unload`.  You can trigger these events and pass in your own collection of event arguments with the `FireEvent` method.

### Inspect Rendered HTML

At any time you can call the `RenderHTML` method to return the HTML that the page would create.  This method executes the Render method that the Page would normally execute when delivering content to the requesting client.

### Detect if testing is enabled

Use the `IsInTestMode` property to inspect if the HttpContext is missing, which would indicate that the page is running in a test.  Also, a boolean `true` value will be added to the `HttpContext.Items["IsInTestMode"]` item.

### Marker added to HTML output

An HTML comment is added to the end of the rendered Page content that indicates the content was rendered by a testable web page.

### Precompile the Web Application on the fly

The `WebApplicationProxy` object can precompile your web application so that you may inspect the controls and masterpages that are effected by the code written into ASPX / ASCX / Masterpage files.

### AutoEvents

When you use the `WebApplicationProxy` to precompile and work with your application, pages and controls that are marked with `AutoEventWireup="true"` will have their event handlers automatically connected to the code-behind.

### Page Event Lifecycle

Use the `TestablePage.RunToEvent` method to execute all of the events on a WebForm leading up to the event that you want to stop at.  Then you can perform your tests with the page in the state that you desire.

### Set Page Control State Easily

Configure your pages that you want to test using the fluid API in the `TestablePage.SetPageState` method.  This will allow you to quickly set properties and call methods on any control on your page.