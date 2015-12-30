WebFormsTest is designed to support any unit test framework in the .NET ecosystem without the need to start a web server to test the .NET code in an ASP.NET web forms application.  This harness does NOT test JavaScript or appearance of a web application.

The typical unit test suite configuration involves a web application that will be tested and a standard class library project that will host the fixtures that will exercise the application code.  In Visual Studio, this configuration can be achieved by:

*  Add a new test project to your solution

![Add new test project](https://raw.githubusercontent.com/csharpfritz/WebFormsTest/docs/doc/AddNewTestProject.png)

*  Choose to add a unit test project to your solution when you create the web project

![New Web Project - Add unit test project](https://github.com/csharpfritz/WebFormsTest/raw/docs/doc/NewWebProject.png)

In both modes, a class library project is created with the MSTest unit test framework enabled.

Next, install the NuGet package for the WebFormsTest harness into BOTH your web application and your test project with this command in the NuGet package management console inside of Visual Studio:

     Install-Package WebFormsTest

Identify a page in your application that you want to test, and modify the signature of that page's code-behind so that the class inherits from `TestablePage` instead of `Page`

     public class _Default : TestablePage

 Now you can test that page by triggering page-level events or providing your own implementation of HttpContext.  Learn more about the different tests you can write in [[Your First Test]]