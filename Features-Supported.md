# Features Supported

The `TestablePage` provides a number of ways that you can interact with your web application to be able to verify functionality.

## Mock HttpContextBase

The TestablePage provides an overridden Context property that inherits from HttpContextBase.  That makes the Context of the page mockable and allows the property to be set.  If the context is not set when it is requested, this property will return an HttpContextWrapper around the context of the current request.

Additionally, the Request, Response, and Session properties of the TestablePage have been replaced with wrapper properties that delegate to the Context.Request, Context.Response, and Context.Session properties.  This behavior allows you to provide a mock implementation of these objects in the Context and the rest of the page will consume this content.

## Fire Page Events


 