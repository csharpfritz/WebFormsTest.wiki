There are sometimes when you want to test interactions with controls, their content, their captured content, or even interactions with MasterPages.  From a TestablePage that you create in your unit tests, the controls collection is empty and its not clear how to gain access to the controls or MasterPages referenced from the ASPX content of your page.  This is where the WebApplicationProxy steps in.

The WebApplicationProxy provides access to the fully compiled ASP.NET application.  Remember: when you compile an ASP.NET web forms application the only content that is compiled is the code-behind files.  The ASPX / ASCX content is interpreted by the ASP.NET build provider and output as a secondary build in a folder hidden somewhere on disk under `Temp\Temporary ASP.NET Files`.. yuck.  If you ever run the ASP.NET precompiler, this is the content that utility generates for you.

The WebApplicationProxy is a static class that will precompile your web project and give you methods to fetch your objects from the fully compiled application in a new AppDomain.  Start using the WebApplicationProxy by calling the Create method and point to the location of your web application source code on disk:

```C#
WebApplicationProxy.Create("c:\dev\MyCoolWebApplication");
WebApplicationProxy.Initialize();
```

The call to Initialize will trigger the precompilation of the application and make take several seconds to complete.  We recommend you do this ONCE per unit test suite that you need to test in order to minimize delays in your testing process.  We believe that the trade-off in this compilation process is more than adequate compared to the delays that automated testing through a browser with a UI test framework would take.

At this point, you can create a fully hydrated instance of any page in your application by calling:

```C#
var sut = WebApplicationProxy.GetPageByLocation<Textbox_StaticId>("/Scenarios/Postback/Textbox_StaticId.aspx");
```

At this point, your `sut` object will contain a `Textbox_StaticId` object for the page located at `/Scenarios/Postback/Textbox_StaticId.aspx`   Cool!  Now you can interact with the codebehind and the contents of that page as though you were in the middle of a request on the web server.