# Release Notes

## v1.0.2 release

- Update `Microsoft.AspNetCore.OpenApi` to 10.0.16.
- Security: ASP.NET Core 10.0.16 includes the fix for [GHSA-rqwp-67g9-2w53](https://github.com/advisories/GHSA-rqwp-67g9-2w53), a denial-of-service vulnerability in ASP.NET Core validation. The repository's NuGet package audits do not report `Microsoft.Extensions.Validation` because it is not present in the resolved NuGet package graph. Applications using the `Microsoft.AspNetCore.App` shared framework must run on the patched 10.0.16 runtime; updating this package reference alone does not update the application runtime.
