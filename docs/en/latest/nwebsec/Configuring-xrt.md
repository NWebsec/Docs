---
title: "X-Robots-Tag"
description: "Control how search engines index your ASP.NET Core site with the X-Robots-Tag header, including PDF and Office files, using NWebsec."
nav_order: 12
parent: "Configuration"
---

# Configuring X-Robots-Tag

You might be familiar with the Robots Exclusion Protocol (REP), often communicated by a robots.txt file on the root of a site or through meta tags in HTML such as:

```html
<meta name="robots" content="noindex, nofollow">
```

REP gives some control over which content search engines will index on your site, i.e. for search engines who respect REP. Remember, you are politely asking search engines to not index your content — but not all search engines are that polite.

In addition to [robots.txt](http://www.robotstxt.org/) and meta tags, some of the major search engines support REP through an HTTP header. The following header is the equivalent to the aforementioned meta tag:

    X-Robots-Tag: noindex, nofollow

Using the HTTP header can be a nice alternative to the robots.txt and the meta tags — especially for content other than html such as PDF, XML or Office files. The header is supported by Bing and Google, refer to these two resources for the nitty gritty details:

- [Prevent a bot from getting "lost in space"](http://www.bing.com/community/site_blogs/b/webmaster/archive/2009/08/21/prevent-a-bot-from-getting-lost-in-space-sem-101.aspx)
- [Robots meta tag and X-Robots-Tag HTTP header specifications](https://developers.google.com/webmasters/control-crawl-index/docs/robots_meta_tag)

NWebsec lets you emit the X-Robots-Tag header as of version 2.1.0. The directives supported are:

- **noindex** - Instructs search engines to not index the page
- **nofollow** - Instructs search engines to not follow links on the page
- **nosnippet** - Instructs search engines to not display a snippet for the page in search results
- **noarchive** - Instructs search engines to not offer a cached version of the page in search results
- **noodp** - Instructs search engines to not use information from the Open Directory Project for the page's title or snippet
- **notranslate** - Instructs search engines to not offer translation of the page in search results (Google only)
- **noimageindex** - Instructs search engines to not index images on the page (Google only)

There are several ways to enable the X-Robots-Tag header:

With [NWebsec.AspNetCore.Middleware](NWebsec.AspNetCore.Middleware.html), you register the middleware in the startup class:

```csharp
public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
{
    ...

    app.UseStaticFiles();

    app.UseXRobotsTag(options => options.NoIndex().NoFollow());

    app.UseMvc(...);
}
```

[NWebsec.AspNetCore.Mvc](NWebsec.AspNetCore.Mvc.html) lets you register an MVC filter:

```csharp
...
using NWebsec.AspNetCore.Mvc;
using NWebsec.AspNetCore.Mvc.Csp;

public void ConfigureServices(IServiceCollection services)
{
    // Add framework services.
    services.AddMvc(opts =>
    {
        opts.Filters.Add(new XRobotsTagAttribute() { NoIndex = true, NoFollow = true });
    });
}
```

You can also set the attribute on controllers and actions, see [NWebsec.AspNetCore.Mvc](NWebsec.AspNetCore.Mvc.html) for details.
