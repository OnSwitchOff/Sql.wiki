# ASP.NET Web API

* Application Lifecycle
* Request Lifecycle

## ASP.NET Application Life Cycle Overview for IIS 7.0

The IIS 7.0 integrated pipeline is a unified request processing pipeline that supports both native-code and managed-code modules. Managed-code modules that implement the IHttpModule interface have access to all events in the request pipeline. For example, a managed-code module can be used for ASP.NET forms authentication for both ASP.NET Web pages (.aspx files) and HTML pages (.htm or .html files). This is true even though HTML pages are treated as static resources by IIS and ASP.NET.

### Architectural Overview

A request in IIS 7.0 Integrated mode passes through stages that are like the stages of requests for ASP.NET resources in IIS 6.0. However, in IIS 7.0, these stages include several additional application events, such as the MapRequestHandler, LogRequest, and PostLogRequest events.

The main difference in processing stages between IIS 7.0 and IIS 6.0 is in how ASP.NET is integrated with the IIS server. In IIS 6.0, there are two request processing pipelines. One pipeline is for native-code ISAPI filters and extension components. The other pipeline is for managed-code application components such as ASP.NET. In IIS 7.0, the ASP.NET runtime is integrated with the Web server so that there is one unified request processing pipeline for all requests. For ASP.NET developers, the benefits of the integrated pipeline are as follows:
- The integrated pipeline raises all the events that are exposed by the HttpApplication object, which enables existing ASP.NET HTTP modules to work in IIS 7.0 Integrated mode.
- Both native-code and managed-code modules can be configured at the Web server, Web site, or Web application level. This includes the built-in ASP.NET managed-code modules for session state, forms authentication, profiles, and role management. Furthermore, managed-code modules can be enabled or disabled for all requests, regardless of whether the request is for an ASP.NET resource like an .aspx file.
- Managed-code modules can be invoked at any stage in the pipeline. This includes before any server processing occurs for the request, after all server processing has occurred, or anywhere in between.
- You can register and enable or disable modules through an application’s Web.config file.

The following illustration shows the configuration of an application's request pipeline. The example includes the following:
* The Anonymous native-code module and the Forms managed-code module (which corresponds to FormsAuthenticationModule). These modules are configured, and they are invoked during the Authentication stage of the request.
* The Basic native-code module and the Windows managed-code module (which corresponds to WindowsAuthenticationModule). They are shown, but they are not configured for the application.
* The Execute handler stage, where the handler (a module scoped to a URL) is invoked to construct the response. For .aspx files, the PageHandlerFactory handler is used to respond to the request. For static files, the native-code StaticFileModule module responds to the request.
* The Trace native-code module. This is shown, but it is not configured for the application.
* The Custom module managed-code class. It is invoked during the Log request stage.

![bb470252 apppipeover(en-us,vs 100)](https://user-images.githubusercontent.com/37346667/234201809-6313589b-4f05-40cd-8ec5-d62f97c2c021.png)

### Life Cycle Stages

1. **A request is made for an application resource.**

The life cycle of an ASP.NET application starts with a request sent by a browser to the Web server.

In Classic mode in IIS 7.0 and in IIS 6.0, the ASP.NET request pipeline is separate from the Web server pipeline. Modules apply only to requests that are routed to the ASP.NET ISAPI extension. If the file-name extension of the requested resource type is not explicitly mapped to ASP.NET, ASP.NET functionality is not invoked for the request because the request is not processed by the ASP.NET runtime.

In integrated mode in IIS 7.0, a unified pipeline handles all requests. When the integrated pipeline receives a request, the request passes through stages that are common to all requests. These stages are represented by the RequestNotification enumeration. All requests can be configured to take advantage of ASP.NET functionality, because that functionality is encapsulated in managed-code modules that have access to the request pipeline. For example, even though the .htm file-name extension is not explicitly mapped to ASP.NET, a request for an HTML page still invokes ASP.NET modules. This enables you to take advantage of ASP.NET authentication and authorization for all resources.

2. **The unified pipeline receives the first request for the application.**

When the unified pipeline receives the first request for any resource in an application, an instance of the ApplicationManager class is created, which is the application domain that the request is processed in. Application domains provide isolation between applications for global variables and enable each application to be unloaded separately. In the application domain, an instance of the HostingEnvironment class is created, which provides access to information about the application, such as the name of the folder where the application is stored.

During the first request, top-level items in the application are compiled if required, which includes application code in the App_Code folder. You can include custom modules and handlers in the App_Code folder as described in Managed-code Modules in IIS 7.0 later in this topic.

3. **Response objects are created for each request.**

After the application domain has been created and the HostingEnvironment object has been instantiated, application objects such as HttpContext, HttpRequest, and HttpResponse are created and initialized. The HttpContext class contains objects that are specific to the current application request, such as the HttpRequest and HttpResponse objects. The HttpRequest object contains information about the current request, which includes cookies and browser information. The HttpResponse object contains the response that is sent to the client, which includes all the rendered output and cookies.

The following are some key differences between IIS 6.0 and IIS 7.0 running in Integrated mode and with the .NET Framework 3.0 or later:
* The SubStatusCode property of the HttpResponse object is available for setting codes that are useful for failed-request tracing. For more information, see Troubleshooting Failed Requests Using Failed Request Tracing in IIS 7.0.
* The Headers property of the HttpResponse object provides access to response headers for the response.
* Two properties of the HttpContext object, IsPostNotification and CurrentNotification, are used when one event handler handles several HttpApplication events.
* The Headers and ServerVariables property of the HttpRequest object are write-enabled.

4. **An HttpApplication object is assigned to the request**

After all application objects have been initialized, the application is started by creating an instance of the HttpApplication class. If the application has a Global.asax file, ASP.NET instead creates an instance of the Global.asax class that is derived from the HttpApplication class. It then uses the derived class to represent the application.

Note

The first time that an ASP.NET page or process is requested in an application, a new instance of the HttpApplication class is created. However, to maximize performance, HttpApplication instances might be reused for multiple requests.

Which ASP.NET modules are loaded (such as the SessionStateModule) depends on the managed-code modules that the application inherits from a parent application. It also depends on which modules are configured in the configuration section of the application's Web.config file. Modules are added or removed in the application's Web.config modules element in the system.webServer section.

5. **The request is processed by the HttpApplication pipeline.**

The following tasks are performed by the HttpApplication class while the request is being processed. The events are useful for page developers who want to run code when key request pipeline events are raised. They are also useful if you are developing a custom module and you want the module to be invoked for all requests to the pipeline. Custom modules implement the IHttpModule interface. In Integrated mode in IIS 7.0, you must register event handlers in a module's Init method.

1. Validate the request, which examines the information sent by the browser and determines whether it contains potentially malicious markup. For more information, see ValidateRequest and Script Exploits Overview.
1. Perform URL mapping, if any URLs have been configured in the UrlMappingsSection section of the Web.config file.
1. Raise the BeginRequest event.
1. Raise the AuthenticateRequest event.
1. Raise the PostAuthenticateRequest event.
1. Raise the AuthorizeRequest event.
1. Raise the PostAuthorizeRequest event.
1. Raise the ResolveRequestCache event.
1. Raise the PostResolveRequestCache event.
1. Raise the MapRequestHandler event. An appropriate handler is selected based on the file-name extension of the requested resource. The handler can be a native-code module such as the IIS 7.0 StaticFileModule or a managed-code module such as the PageHandlerFactory class (which handles .aspx files).
1. Raise the PostMapRequestHandler event.
1. Raise the AcquireRequestState event.
1. Raise the PostAcquireRequestState event.
1. Raise the PreRequestHandlerExecute event.
1. Call the ProcessRequest method (or the asynchronous version IHttpAsyncHandler.BeginProcessRequest) of the appropriate IHttpHandler class for the request. For example, if the request is for a page, the current page instance handles the request.
1. Raise the PostRequestHandlerExecute event.
1. Raise the ReleaseRequestState event.
1. Raise the PostReleaseRequestState event.
1. Perform response filtering if the Filter property is defined.
1. Raise the UpdateRequestCache event.
1. Raise the PostUpdateRequestCache event.
1. Raise the LogRequest event.
1. Raise the PostLogRequest event.
1. Raise the EndRequest event.
1. Raise the PreSendRequestHeaders event.
1. Raise the PreSendRequestContent event.

Note

The MapRequestHandler, LogRequest, and PostLogRequest events are supported only if the application is running in Integrated mode in IIS 7.0 and with the .NET Framework 3.0 or later.

## Request Life Cycle

The ASP.NET Core MVC Request Life Cycle is a sequence of events, stages or components that interact with each other to process an HTTP request and generate a response that goes back to the client. In this article, we will discuss each and every stage of ASP.NET Core MVC Request Life Cycle in detail.

```mermaid
flowchart LR
    A[*]-->|Http Request| B[Middleware] --> C[Routing] --> D[Controller Initialization] --> E[Action Method Execution] --> F[Result Execution] 
    F-->|Data Result| G[*]
    F-->|View Result| H[View Rendering] -->|Response| I[*]
```

1. Middleware

**Middleware** component forms the basic building block of application HTTP pipeline. These are a series of components that are combined to form a request pipeline in order to handle any incoming request.

2. Routing

**Routing** is a middleware component that implements MVC framework. The routing Middleware component decides how an incoming request can be mapped to Controllers and actions methods, with the help of convention routes and attribute routes.

3. Controller Initialization

At this stage of ASP.NET MVC Core Request Life Cycle, the process of initialization and execution of controllers takes place. Controllers are responsible for handling incoming requests. The controller selects the appropriate action methods on the basis of route templates provided.

4. Action method execution

After the controllers are initialized, the action methods are executed and returns a view which contains Html document to be returned as response to the browser.

5. Result Execution

During this stage of ASP.NET MVC Core Request Life Cycle, result i.e. the response generated to the original HTTP request, is executed. If an action method returns a view result, the MVC view engine renders a view and returns the HTML response. If result is not of view type, then action method will generate its own response.

### Middleware

Middleware component forms the basic building block of the application'a HTTP pipeline. These are aseries of components that are combined to form a request pipeline in order to handle any incoming request. Whenever a new request comes, it is passed to the first middleware component. The component then decides, whether to generate a response after handling that incoming request or to pass it to the next component. The response is sent back along these components, once the request has been handled.

Most middleware components are implemented as standalone classes, which are content generating middleware. Now, we will be creating a content generating middleware component by adding ContentComponent.cs class.
```C#
using System.Text;  
using System.Threading.Tasks;  
using Microsoft.AspNetCore.Http;  
namespace WebApplication  
{  
  public class ContentComponent   
   {  
     private RequestDelegate nextComponent;  
     public ContentComponent(RequestDelegate nextMiddleware) => nextComponent = nextMiddleware;  
     public async Task Invoke(HttpContext httpContext)  
      {  
        if (httpContext.Request.Path.ToString().ToLower() == "/edit")  
         {  
           await httpContext.Response.WriteAsync("This is edit URL component", Encoding.UTF8);  
         }  
        else
         {  
           await nextComponent.Invoke(httpContext);  
         }  
      }  
   }  
}  
```

This ContentComponent middleware component is defining a constructor, and inside constructor its taking RequestDelegate object. This RequestDelegate object represents the next middleware component. ContentComponent component also defines an Invoke method. When ASP.NET Core application receives an incoming request, the Invoke method is called.
 
The HttpContext argument of the Invoke method provides information about the incoming HTTP request and the generated response that will be sent back to the client. The invoke method of  ContentComponent class checks whether incoming request is sent to /edit URL or not. If the request has been sent to /edit url then, in response a text message is sent.

### Routing

Routing is a middleware component that implements MVC framework. In ASP.NET Core, the routing system is used to handle MVC URLs. The routing Middleware component decides how an incoming request can be mapped to Controllers and actions methods, with the help of convention routes and attribute routes. Routing bridges middleware and MVC framework by mapping incoming request to controller action methods.
 
In a particular application, MVC registers one or more routes using MapRoute method. MVC provides default routes that are given a name and a template to match incoming request URLs. The Controllers and action variables are placeholders that are replaced by matching segments of the URL.
These routes are passed into and consumed by routing middleware.

![routing](https://user-images.githubusercontent.com/37346667/234194088-173bab8f-de9d-426c-9697-f2ff5b2517f3.png)

In ASP.NET Core, routing maps an incoming request to RouteHandler class, which is then passes as the collection of routes to the routing middleware. The routing middleware executes MVC RouteHandler for each route. If a matching controller and action method is found on a particular route, then the requested data is forwarded to the rest of the MVC framework which will generate a response.

There are two types of routing available in MVC which are:

- Convention routing

This routing type uses application wide patterns to match a different URL to various controller action methods. Convention routes represent default possible routes that can be defined with the help of controller and action methods.

- Attribute routing

This type of routing is implemented through attributes and applied directly to a specific controller or action method.

The convention routing methodology is implemented inside startup.cs file. In startup.cs, the UseMvc() method registers the routes, that are being supplied to it as a parameter inside MapRoute method.
```C#
public void Configure(IApplicationBuilder app, IHostingEnvironment env)
{  
    app.UseMvc(routes =>
    {  
        routes.MapRoute(  
        name: "default",  
        template: "{controller=Home}/{action=Index}/{id?}");  
    });  
}  
```
A route attribute is defined on top of an action method inside controller class.
```C#
public class MoviesController: Controller
{  
    [Route(“movies / released / {year}/{month:regex(\\d{4})}”)]    
    public ActionResult ByReleaseYear(int year, int month)
    {  
        return Content(year + ”/”+month);    
    }  
}  
```

### Controller Initialization

At this stage, the process of initialization and execution of controllers takes place. Controllers are responsible for handling incoming requests which is done by mapping request to appropriate action method. The controller selects the appropriate action methods (to generate response) on the basis of route templates provided. A controller class inherits from controller base class. A controller class suffix class name with the Controller keyword.

![Controller Initialization](https://user-images.githubusercontent.com/37346667/234195331-e0108b36-2e59-45e6-8690-dcf9e0e6cff1.png)

The MVC RouteHandler is responsible for selecting an action method candidate in the form of action descriptor. The RouteHandler then passes the action descriptor into a class called Controller action invoker. The class called Controller factory creates instance of a controller to be used by controller action method. The controller factory class depends on controller activator for controller instantiation.
 
After action method is selected, instance of controller is created to handle request. Controller instance provides several features such as action methods, action filters and action result. The activator uses the controller type info property on action descriptor to instantiate the controller by name. once the controller is created, the rest of the action method execution pipeline can run.
 
The controller factory is the component that is responsible for creating controller instance. The controller factory implements an interface called IControllerFactory. This interface contains two methods which are called CreateController and ReleaseController.

### Action Method Execution Process

- **Authorization filters** authorize or deny any incoming request.
- **Controller Creation** Instantiate Controller object.
- **Model Binding** bind incoming request to Action method parameters.
- **Action Filters** OnActionExecuting method is always called before the action method is invoked.
- **Action method** inside controller classes executes logic to create Action Result. Action method returns action results to generate response.
- **Action Filters** OnActionExecuted method called is always called after the action method has been invoked.

### Authorization Filters

In ASP.NET Core MVC, there is an attribute called Authorize. Authorize is a filter, which can be applied to an action and it will be called by a MVC Core framework before and after that action or its result are executed.
 
These filters are used to provide security to application, including user authorization. If authorize attribute is applied to an action method, before the action is executed, the attribute will check if the current user is logged in or not. If not it will redirect the user to the login page. Authorization filters authorize or deny any incoming request.

In the below code example, Authorize Authorization filter(predefined filter) has been used over Index action method. 
```C#
[Authorize]  
public ViewResult Index() 
{  
    return View();  
}
```

The OnAuthorization method authorizes an HTTP request.
```C#
namespace WebApplication;  
public interface IAuthorizationFilter: IFilterMetadata
{  
   void OnAuthorization(AuthorizationFilterContext content);  
} 
```

Now I have demonstrated, how to create a custom Authorization filter. A class file called OnlyHttpsAttribute.cs has been created which defines the action filter.
```C#
using System;  
using Microsoft.AspNetCore.Http;  
using Microsoft.AspNetCore.Mvc;  
using Microsoft.AspNetCore.Mvc.Filters;  
namespace WebApplication;
  
public class OnlyHttpsAttribute: IAuthorizationFilter
{  
    public void OnAuthorization(AuthorizationFilterContext approve)
    {  
        if (!approve.HttpContext.Request.IsHttps) 
        {  
            approve.Result = new StatusCodeResult(StatusCodes.Status403Forbidden);  
        }  
    }  
} 
```

In the below example, OnlyHttps attribute has been applied to the Home controller
```C#
using Microsoft.AspNetCore.Mvc;  
using WebApplication;  
namespace Controllers;  
[OnlyHttps]  
public class HomeController: Controller
{  
    public ViewResult Index() => View("Message", "this URL is working fine");  
} 
```

### Model Binding

Model binding maps incoming request to action method parameters. Action method parameters are inputs for an action method. Using data values acquired from HTTP request, model binding creates objects that an action method takes as an argument.
 
The model binders are the components which provide data values from incoming request to invoke action methods. The model binders search for these data values under three scenarios which are
* Form data values
* Routing variables
* Query strings

Each of these sources are examined in sequence until and unless an argument value is found.
 
Let’s consider a controller class as follows
```C#
public class CustomerController: Controller
{  
    public ActionResult Edit(int id)
    {  
        return Content("id=", +id);  
    }  
} 
```
Now, suppose i requested an URL as `/Customer/Edit/1`
 
Here 1 is the value of id property. MVC translated that part of the URL and used it as the argument when it called the Edit method in the Customer controller class to service the request.To invoke the Edit method, MVC requires a certain type of value for the argument id, therefore model binding provide data values to invoke action methods.

### Action Filters

Action filters are used to execute tasks instantly before and after action method execution is performed. In order to apply some logic to action methods, without having to add extra code to the controller class, action filters can be used either above the action method itself or above the Controller class.
 
Action filter implements two types of interfaces which are IActionFilter and IAsyncActionFilter.
 
The IActionFilter interface which defines action filter is as follows
```C#
public interface IActionFilter: IFilterMetadata 
{  
    void OnActionExecuting(ActionExecutingContext content);  
    void OnActionExecuted(ActionExecutedContext content);  
} 
```

The method OnActionExecuting is always called before the action method is invoked, and the method OnActionExecuted is always called after the action method has been invoked, whenever an action filter is applied to an action method.
 
Whenever an action filter is created, the data is provided using two different context classes, ActionExecutingContext and ActionExecutedContext.
 
Now I will demonstrate, how to create a custom action filter by deriving a class from the ActionFilterAttribute class. A class file called ActionAttribute.cs has been created which defines the action filter.
```C#
public class ActionAttribute: ActionFilterAttribute
{  
    private Stopwatch a;  
    public override void OnActionExecuting(ActionExecutingContext content) 
    {  
        a = Stopwatch.StartNew();  
    }  
    public override void OnActionExecuted(ActionExecutedContext content)
    {  
        a.Stop();  
        string output = "<div> calculated time is: " + $" {a.Elapsed.TotalMilliseconds} ms </div>";    
        byte[] bytes = Encoding.ASCII.GetBytes(output);  
        content.HttpContext.Response.Body.Write(bytes, 0, bytes.Length);  
    }  
}
```

In the below example, Action attribute has been applied to the Home controller
```C#
[Action]  
public class HomeController: Controller
{  
    public ViewResult Index() => View("Message", "This index action is executed between action attribute");     
}  
```

### Action Method Execution

Action methods return objects that implements the IActionResult interface from the Microsoft.AspNetCore.Mvc namespace. The various types of response from the controller such as rendering a view or redirecting the client to another URL, all these responses are handled by IActionResult object, commonly known as action result.
 
When an an action result is returned by a specific action method, MVC calls its ExecuteResultAsync method, which generates response on behalf of the action method. The ActionContext argument provides context data for generating the response, including the HttpResponse object.
 
Controllers contain Action methods whose responsibility is to generate a response to an incoming request. An action method is any public method inside a controller that responds to incoming requests.
```C#
Public class HomeController: Controller 
{  
    Public IActionResult Edit() 
    {  
        Return View();  
    }  
} 
```
Here, Edit action method is defined inside Home controller.

```C#
public class HomeController: Controller
{  
    public ViewResult Index() => View("Form");  
} 
```
Here, Index method is defined inside Home controller, which is returning a view.

### Result Execution

The action method returns action result. This action result is the base class for all action results in asp.net mvc. Depending on the result of an action method, it will return an instance of one of the classes that derive from action result.

Different types of action result are
<html>
<body>
<!--StartFragment-->

TYPES | HELPER METHOD | DESCRIPTION
-- | -- | --
ViewResult | View() | Renders a view and retun HTML content
PartialViewResult | PartialView() | Returns partial view
ContentResult | Content() | Returns simple text
RedirectResult | Rediect() | Redirect result to URL
RedirectToRouteResult | RedirectToAction() | Redirect to an action method
JsonResult | Json() | Returns serialized json object
FileResult | File() | Returs a file
HttpNotFoundResult | HttpNotFound() | Returns not found or 404 error
EmptyResult |   | When action does not return values

<!--EndFragment-->
</body>
</html>

During this stage of ASP.NET MVC Core Request Life Cycle, result i.e. the response generated to the original HTTP request, is executed. If an action method returns a view result, the MVC view engine renders a view and returns the HTML response. If result is not of view type, then action method will generate its own response.
```C#
public class HomeController: Controller
{  
   public ViewResult Index() => View("Form");  
   public ViewResult ReceiveForm(string name, string state) => View("Details",$ "{name} lives in {state}");  
} 
```
In the above example Index action method is returning a view result, therefore the MVC view engine renders a view and returns the HTML response, which is a simple form.The following table lists the stages of the ASP.NET application life cycle with Integrated mode in IIS 7.0.

## App startup in ASP.NET Core

ASP.NET Core apps created with the web templates contain the application startup code in the Program.cs file.

The following app startup code supports:
* Razor Pages
* MVC controllers with views
* Web API with controllers
* Minimal APIs

```C#
var builder = WebApplication.CreateBuilder(args);

// Add services to the container.
builder.Services.AddRazorPages();
builder.Services.AddControllersWithViews();

var app = builder.Build();

// Configure the HTTP request pipeline.
if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Error");
    app.UseHsts();
}

app.UseHttpsRedirection();
app.UseStaticFiles();

app.UseAuthorization();

app.MapGet("/hi", () => "Hello!");

app.MapDefaultControllerRoute();
app.MapRazorPages();

app.Run();
```

Apps using EventSource can measure the startup time to understand and optimize startup performance. The ServerReady event in Microsoft.AspNetCore.Hosting represents the point where the server is ready to respond to requests.

### Extend Startup with startup filters

Use IStartupFilter:
* To configure middleware at the beginning or end of an app's middleware pipeline without an explicit call to Use{Middleware}. Use IStartupFilter to add defaults to the beginning of the pipeline without explicitly registering the default middleware. IStartupFilter allows a different component to call Use{Middleware} on behalf of the app author.
* To create a pipeline of Configure methods. IStartupFilter.Configure can set a middleware to run before or after middleware added by libraries.

IStartupFilter implements Configure, which receives and returns an Action<IApplicationBuilder>. An IApplicationBuilder defines a class to configure an app's request pipeline. For more information, see Create a middleware pipeline with IApplicationBuilder.

Each IStartupFilter can add one or more middlewares in the request pipeline. The filters are invoked in the order they were added to the service container. Filters may add middleware before or after passing control to the next filter, thus they append to the beginning or end of the app pipeline.

The following example demonstrates how to register a middleware with IStartupFilter. The RequestSetOptionsMiddleware middleware sets an options value from a query string parameter:
```C#
public class RequestSetOptionsMiddleware
{
    private readonly RequestDelegate _next;

    public RequestSetOptionsMiddleware(RequestDelegate next)
    {
        _next = next;
    }

    // Test with https://localhost:5001/Privacy/?option=Hello
    public async Task Invoke(HttpContext httpContext)
    {
        var option = httpContext.Request.Query["option"];

        if (!string.IsNullOrWhiteSpace(option))
        {
            httpContext.Items["option"] = WebUtility.HtmlEncode(option);
        }

        await _next(httpContext);
    }
}
```

The RequestSetOptionsMiddleware is configured in the RequestSetOptionsStartupFilter class:
```C#
namespace WebStartup.Middleware;

public class RequestSetOptionsStartupFilter : IStartupFilter
{
    public Action<IApplicationBuilder> Configure(Action<IApplicationBuilder> next)
    {
        return builder =>
        {
            builder.UseMiddleware<RequestSetOptionsMiddleware>();
            next(builder);
        };
    }
}
```

The IStartupFilter is registered in Program.cs:
```C#
using WebStartup.Middleware;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddRazorPages();
builder.Services.AddTransient<IStartupFilter,
                      RequestSetOptionsStartupFilter>();

var app = builder.Build();

if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Error");
    app.UseHsts();
}

app.UseHttpsRedirection();
app.UseStaticFiles();

app.UseRouting();

app.UseAuthorization();

app.MapRazorPages();

app.Run();
```

When a query string parameter for option is provided, the middleware processes the value assignment before the ASP.NET Core middleware renders the response:
```CSHTML
@page
@model PrivacyModel
@{
    ViewData["Title"] = "Privacy Policy";
}
<h1>@ViewData["Title"]</h1>

<p> Append query string ?option=hello</p>
Option String: @HttpContext.Items["option"];
```

Middleware execution order is set by the order of IStartupFilter registrations:

Multiple IStartupFilter implementations may interact with the same objects. If ordering is important, order their IStartupFilter service registrations to match the order that their middlewares should run.

Libraries may add middleware with one or more IStartupFilter implementations that run before or after other app middleware registered with IStartupFilter. To invoke an IStartupFilter middleware before a middleware added by a library's IStartupFilter:

Position the service registration before the library is added to the service container.
To invoke afterward, position the service registration after the library is added.

Note: You can't extend the ASP.NET Core app when you override Configure.

## ASP.NET Core Initialization

ASP.NET Core ushers in a new generation of ASP.NET applications. This new generation of application can run on many platforms such as Windows, Mac, Linux and Docker. Running cross platform means dropping the need for Internet Information Services (IIS) to host the application.

In addition, ASP.NET Core has been engineered with dependency injection and a modular HTTP middleware pipeline to facilitate application services. Together these changes affect the way that ASP.NET Core applications are structured and initialized. Let's look at the startup process and get an understanding where all of the pieces fit and why each is important.

Prior to ASP.NET Core, ASP.NET Framework applications were loaded by IIS. The executable InetMgr.exe creates and calls a managed web application's entry point. The HttpApplication.Application_Start() event is fired during this initialization process. A developer's first chance to execute code was to handle the Application_Start event in Global.asax.

In ASP.NET Core, the Global.asax file is no longer available as has been replaced with a new initialization process.

![app-init](https://user-images.githubusercontent.com/37346667/234208619-927729da-322b-4db9-800d-313d65a5dfc3.jpg)

ASP.NET Core applications are a .NET Core Console application that calls into ASP.NET specific libraries. This is a fundamental change in how ASP.NET Core applications are developed. Instead of the application being hosted by IIS, all of the ASP.NET hosting libraries are executed from within Program.cs. This means that a single .NET tool chain can be used for both .NET Core Console applications and ASP.NET Core applications. The benefits of the new architecture allow for more control by the developer over initialization and the hosting environment.
```C#
public class Program
    {
        public static void Main(string[] args)
        {
            var host = new WebHostBuilder()
                .UseKestrel()
                .UseContentRoot(Directory.GetCurrentDirectory())
                .UseIISIntegration()
                .UseStartup<Startup>() // Invokes Configure & ConfigureServices on Startup
                .Build();
    
            host.Run();
        }
    }
```

In this excerpt from the Main method of an ASP.NET Core app, Main is responsible for initializing the web host, invoking startup and running the app. Additional settings and hosting functionality can be configured and added to the WebHostBuilder. The host will invoke the Configure and ConfigureServices methods on the application's Startup class.

### Startup

ASP.NET Core provides complete control over the application's life cycle. The Startup class is called by the Main method of the application, this is where configuration takes place and services for the application are specified.

When the Startup class is initialized, the application's settings are fetched from appsettings by the ConfigurationBuilder. After the settings are read, the ConfigureServices method is invoked allowing services to be resolved from the dependency injection container and created before configuration takes place.

Next the Configure method is invoked. Here application settings are applied and middleware components are registered in the application pipeline.
```C#
public Startup(IHostingEnvironment env)
{
    var builder = new ConfigurationBuilder()
        .SetBasePath(env.ContentRootPath)
        .AddJsonFile("appsettings.json", optional: true, reloadOnChange: true)
        .AddJsonFile($"appsettings.{env.EnvironmentName}.json", optional: true)
        .AddEnvironmentVariables();
    Configuration = builder.Build();
}
```

### ConfigureServices

The ConfigureServices method is where services are added to the application's service container. ASP.NET Core uses a dependency injection container to resolve dependencies versus hard-coding concrete implementations. Middleware, frameworks, authentication services and more can be added to the services container.
```C#
public void ConfigureServices(IServiceCollection services)
{
    // Add framework services.
    services.AddDbContext<ApplicationDbContext>(options =>
        options.UseSqlServer(Configuration.GetConnectionString("DefaultConnection")));
    
    services.AddIdentity<ApplicationUser, IdentityRole>()
        .AddEntityFrameworkStores<ApplicationDbContext>()
        .AddDefaultTokenProviders();
    
    services.AddMvc();
    
    // Add application services.
    services.AddTransient<IEmailSender, AuthMessageSender>();
    services.AddTransient<ISmsSender, AuthMessageSender>();
}
```
In the example above, the call to AddMvc will add the necessary services for MVC to the services container. Individual application services are added with the Add[Transient|Scoped|Singleton] methods. These methods map an abstract type to a concrete service for a specific lifetime. Choosing the right lifetime - Transient, Scoped, Singleton - will depend on how your service is intended to interact with the application.

When adding services, the types are specified where TService is the Type, typically an interface, and TImplementation is the concrete class that will be used to satisfy the interface.

### Configure

In the request pipeline, middleware components are initialized. The Configure method is used to specify how the ASP.NET application will respond to individual HTTP requests in the form of middleware.

Middleware in ASP.NET Core are built from extension methods on IApplicationBuilder and give developers direct access to HTTP requests. Typical Use*Action* middleware will handle requests and responses and pass the request on to the next component in the pipeline for further action. In addition, Run and Map middleware delegates are used for less common scenarios - these delegates will terminate or branch the request pipeline. Additional services like IHostingEnvironment and ILoggerFactory may also be configured, these services are initialized in the ConfigureServices method.
```C#
public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
{
    loggerFactory.AddConsole(Configuration.GetSection("Logging"));
    loggerFactory.AddDebug();
    
    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
        app.UseDatabaseErrorPage();
        app.UseBrowserLink();
    }
    else
    {
        app.UseExceptionHandler("/Home/Error");
    }
    
    app.UseStaticFiles();
    
    app.UseIdentity();
    
    // Add external authentication middleware below. To configure them please see http://go.microsoft.com/fwlink/?LinkID=532715
    
    app.UseMvc(routes =>
    {
        routes.MapRoute(
            name: "default",
            template: "{controller=Home}/{action=Index}/{id?}");
    });
}
```
Each Use extension method adds middleware to the request pipeline. If we look at the Configure method generated by the ASP.NET Core project template, we'll see several pieces of middleware have already been defined for us. Because of the modular design of IApplicationBuilder, middleware can be added for specific deployment scenarios such as development and production. In the default project template, alternative exception handling is added with UseDeveloperExceptionPage and UseDatabaseErrorPage middleware.

Other middleware used by default includes:
* UseStaticFiles allows the application to serve static resources.
* UseIdentity enables ASP.NET authentication for the application.
* UseMvc adds MVC to the pipeline and allows configuration of routing.

This ability to add application features ad-hoc gives developers the flexibility to adapt the application to fit their needs.

ASP.NET Core is a new generation of ASP.NET applications built to run everywhere. It allows greater flexibility and control over the initialization, configuration and customization. Each part of the application's initialization is designed to be intuitive with a clear separation of responsibility.