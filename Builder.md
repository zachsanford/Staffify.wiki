In the builder, I define what services will be used by the web application and their lifecycles. For this web application I will only be using two. The first is for the database, which will be used for the entire lifespan of the web server. Of course it is based on my [Database class](https://github.com/zachsanford/WRM-Software-Assessment/wiki/Database#%EF%B8%8F-class).

```c#
builder.Services.AddScoped<Database>();
```

The second is a service that will exist just for the user session. This is based off of the [AppSingletonData class](https://github.com/zachsanford/WRM-Software-Assessment/wiki/Models#-appsingletondata).

```c#
builder.Services.AddSingleton<AppSingletonData>();
```

Because these are added, they can be injected throughout the project.