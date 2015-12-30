WebFormsTest is in very early stages, and there are some limitations that prevent complete testing of an average web forms project:

*  No page compilation - ASPX and ASCX page content is not compiled by the harness yet.  This means that any code that relies on the content of the template page will not be functional, which includes the construction of the controls on a page.

*  No auto-event support - AutoEvent is a feature that is declared in an ASPX or ASCX directive that instructs the ASP.NET build provider to identify specially named methods that look like event handlers and attach them to the events that they should handle.  
  *  Work-Around:  Explicitly attach your event handlers to the events you would like them to handle and disable the autoevent feature by setting `AutoEvent="false"` in your page or control directive

*  No support for App_Code folder contents

*  No support for testing user controls (ASCX.cs files)