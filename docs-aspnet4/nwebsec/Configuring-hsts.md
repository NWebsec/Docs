---
title: "Strict-Transport-Security"
description: "Configure HTTP Strict Transport Security (HSTS) in ASP.NET 4 with NWebsec, using web.config or OWIN middleware, including the preload option."
nav_order: 6
parent: "Configuration"
---

# Configuring Strict-Transport-Security

There are five configuration options:

- **max-age** is a `TimeSpan` (see [TimeSpan.Parse](http://msdn.microsoft.com/en-us/library/se73z7b9.aspx))
- **includeSubdomains** adds *includeSubDomains* in the header, defaults to *false*
- **preload** adds the *preload* directive, defaults to *false*. Max-age must be at least 18 weeks, and includeSubdomains must be enabled to use the preload directive. See the [Chromium HSTS docs](http://www.chromium.org/sts) for details.
- **httpsOnly** ensures that the HSTS header is set over secure connections only, defaults to *true*.
- **upgradeInsecureRequests** sets the HSTS header only for UAs that supports [Upgrade insecure requests](Upgrade-insecure-requests.html). This setting cannot be combined with **preload**.

> **upgradeInsecureRequests** is intended to be used in combination with the [Upgrade insecure requests](Upgrade-insecure-requests.html) CSP directive.
{: .note }

| Configuration | Resulting header |
|----|----|
| max-age="00:00:00" | Strict-Transport-Security: max-age=0 |
| max-age="12:00:00" | Strict-Transport-Security: max-age=43200 |
| max-age="365" includeSubdomains="true" | Strict-Transport-Security: max-age=31536000; includeSubDomains |
| max-age="365" includeSubdomains="true" preload="true" | Strict-Transport-Security: max-age=31536000; includeSubDomains; preload |

In web.config:

```xml
<strict-Transport-Security max-age="365" />
<strict-Transport-Security max-age="00:30:00" includeSubdomains="true" />
<strict-Transport-Security max-age="365" includeSubdomains="true" preload="true"/>
<strict-Transport-Security max-age="365" upgradeInsecureRequests="true"/>
```

[NWebsec.Owin](NWebsec.Owin.html): Register the middleware in the OWIN startup class:

```csharp
using NWebsec.Owin;
...
public void Configuration(IAppBuilder app)
{
    app.UseHsts(options => options.MaxAge(days:30).IncludeSubdomains());
    //app.UseHsts(options => options.MaxAge(days:365).IncludeSubdomains().Preload());
    //app.UseHsts(options => options.MaxAge(days:365).UpgradeInsecureRequests());
}
```
