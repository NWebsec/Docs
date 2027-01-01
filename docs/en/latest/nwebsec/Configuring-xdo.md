---
title: "X-Download-Options"
description: "Send the X-Download-Options: noopen header from an ASP.NET Core application, using NWebsec middleware or an MVC attribute."
nav_order: 11
parent: "Configuration"
---

# Configuring X-Download-Options

There are two settings:

| Configuration   | Resulting header           |
|-----------------|----------------------------|
| enabled="false" | None                       |
| enabled="true"  | X-Download-Options: noopen |

Register the middleware in the OWIN startup class:

```csharp
public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
{
    ...

    app.UseStaticFiles();

    app.UseXDownloadOptions();

    app.UseMvc(...);
}
```

Or as an MVC attribute (which defaults to true):

```csharp
[XDownloadOptions]
[XDownloadOptions(Enabled = false)]
```

The header is omitted for redirects.
