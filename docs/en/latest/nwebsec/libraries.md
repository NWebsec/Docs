---
title: "NWebsec libraries"
description: "Overview of the NWebsec libraries for ASP.NET Core: middleware for security headers, MVC attributes for overrides, and tag helpers for CSP nonces."
nav_order: 3
has_children: true
has_toc: false
---

# NWebsec libraries


NWebsec is made up of several libraries, each offering different approaches to improve the security of your web applications.

## NWebsec Middleware

[NWebsec.AspNetCore.Middleware](NWebsec.AspNetCore.Middleware.html) offers ASP.NET Core middleware for many of NWebsec's features.

## NWebsec for Mvc

[NWebsec.AspNetCore.Mvc](NWebsec.AspNetCore.Mvc.html) configures NWebsec through MVC attributes. This is useful when you need to do adjustments to the application wide config from NWebsec.AspNetCore.Middleware for particular controllers or actions.

## NWebsec TagHelpers

[NWebsec.AspNetCore.Mvc.TagHelpers](NWebsec.AspNetCore.Mvc.TagHelpers.html) lets you add content specific security settings, such as CSP nonces, straight in your Razr views.
