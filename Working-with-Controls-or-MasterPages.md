There are sometimes when you want to test interactions with controls, their content, their captured content, or even interactions with MasterPages.  From a TestablePage that you create in your unit tests, the controls collection is empty and its not clear how to gain access to the controls or MasterPages referenced from the ASPX content of your page.  This is where the WebApplicationProxy steps in.

The WebApplicationProxy provides access to the fully compiled ASP.NET application.  Remember: when you compile an ASP.NET web forms application the only content that is compiled is the code-behind files.  The ASPX / ASCX content is interpreted by the ASP.NET build provider and output as a secondary build in a folder hidden somewhere on disk under `Temp\Temporary ASP.NET Files`.. yuck.  If you ever run the ASP.NET precompiler, this is the content that utility generates for you.

In a test project that has already initialized the WebApplicationProxy for a page, you can 

At this point, you can create a fully hydrated instance of any page in your application by calling:

```C#
var sut = WebApplicationProxy.GetPageByLocation<Textbox_StaticId>("/Scenarios/Postback/Textbox_StaticId.aspx");
```

At this point, your `sut` object will contain an instance of the `Textbox_StaticId` object for the page located at `/Scenarios/Postback/Textbox_StaticId.aspx`   Cool!  Now you can interact with the contents of that page as though you were in the middle of a request on the web server.  