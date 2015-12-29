WebFormsTest is designed to support any unit test framework in the .NET ecosystem without the need to start a web server to test the .NET code in an ASP.NET web forms application.  This harness does NOT test JavaScript or appearance of a web application.

The typical unit test suite configuration involves a web application that will be tested and a standard class library project that will host the fixtures that will exercise the application code.  In Visual Studio, this configuration can be achieved by:

1.  