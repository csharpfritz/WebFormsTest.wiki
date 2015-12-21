Welcome to the WebFormsTest wiki!

Learn how to use this test harness to help you test your ASP.NET Web Forms code.

## Getting Started

Get started with this unit test harness by creating a new project for use with your favorite unit test framework in the same solution as your ASP.NET web project containing the web forms that you want to exercise.  Within this class library, called `MyTestProjectName` in this sample, add your favorite unit-test framework (mine is xUnit) and the test-harness with NuGet by entering the following commands in the NuGet Package Manager Console:

    Install-Package xunit -ProjectName MyTestProjectName

    Install-Package WebFormsTest -ProjectName MyTestProjectName

Next, you also need to add a reference from your Web Project to the harness.  Given your web project is named `MyWebProject` you can install the harness with this command in the package manager console:

    Install-Package WebFormsTest -ProjectName MyWebProject

For each Page that you want to test, edit the code-behind in the `.aspx.cs` or `.aspx.vs` file so that the page inherits from `TestablePage` instead of `Page`:

    public class _Default : TestablePage {
    }

The TestablePage class inherits from `Page` and will provide the same interface to your web application that it was expecting.  Additionally, no additional code is activated if there is an HttpContext present when the page class is constructed.

