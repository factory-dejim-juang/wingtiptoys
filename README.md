# Wingtip Toys

Wingtip Toys is a sample online store based on Microsoft's Wingtip Toys Store demo. It demonstrates a classic ASP.NET Web Forms application backed by SQL Server, with additional configuration helpers for Cloud Foundry and a Windows-container image.

This is a legacy sample intended for learning and experimentation, not a production-ready store.

## What the application does

- Lists toys by category and shows product details.
- Provides a shopping cart and sample PayPal Express Checkout flow.
- Supports user accounts through ASP.NET Identity and includes an administrator-only area.
- Seeds the catalog with five categories and 16 sample products.

## Technology

- ASP.NET Web Forms and `System.Web` on .NET Framework 4.5.2.
- Entity Framework 6 for catalog and account data in SQL Server.
- ASP.NET Identity and OWIN for account sign-in.
- Steeltoe configuration support for Cloud Foundry user-provided services.
- A Dockerfile based on the ASP.NET Framework 4.8 Windows Server Core image.

The application itself targets .NET Framework 4.5.2; the Docker image uses the .NET Framework 4.8 ASP.NET runtime.

## Repository layout

```text
WingtipToys/
  WingtipToys.sln              Visual Studio solution
  WingtipToys/                 Web Forms application
    Account/                   Registration, sign-in, and account pages
    Admin/                     Administrator page
    App_Start/                 Routing, identity, and configuration setup
    Checkout/                  PayPal Express Checkout pages
    Logic/                     Cart, role, and checkout logic
    Models/                    Entity Framework models and database setup
    Dockerfile                 Windows-container image definition
azure-pipelines.yml            Docker image build pipeline
azure-pipelines-1.yml          Alternate Docker image build pipeline
```

## Run locally

You will need Windows, Visual Studio with the .NET Framework 4.5.2 targeting pack and IIS Express, and access to a SQL Server instance. Restore the solution's NuGet packages before building.

1. Open `WingtipToys/WingtipToys.sln` in Visual Studio.
2. Set the `WingtipToys` and `DefaultConnection` connection strings in `WingtipToys/WingtipToys/Web.config` to databases your SQL Server instance can create or access.
3. Build the solution and start the `WingtipToys` web project with IIS Express.

The catalog uses the `WingtipToys` connection string. ASP.NET Identity uses `DefaultConnection`. On first use, the catalog initializer creates and seeds the sample catalog. Run a single application instance when initializing a new database. The initializer can drop and recreate the catalog database if its model changes, so do not point this sample at data you need to keep.

## Database configuration

The application has separate Entity Framework contexts for the store and user accounts. On Cloud Foundry, each context looks for a user-provided service with a specific name before falling back to its corresponding connection string in `Web.config`.

| Data | Cloud Foundry user-provided service name | `Web.config` fallback |
| --- | --- | --- |
| Store catalog, cart, and orders | `wingtiptoysdb` | `WingtipToys` |
| User accounts and roles | `wingtiptoysuserdb` | `DefaultConnection` |

The service credentials can provide a complete `connectionstring`, or the host, username, password, and database name fields used by the helper to construct one.

The configuration system also loads `appsettings.json`, `appsettings.{Environment}.json`, `secrets/appsettings.secrets.json`, Cloud Foundry settings, and environment variables. However, the current database contexts do not use `ConnectionStrings` values from those JSON files as a database fallback: without the matching Cloud Foundry service, they use `Web.config`.

## Docker and CI

`WingtipToys/WingtipToys/Dockerfile` uses `mcr.microsoft.com/dotnet/framework/aspnet:4.8-windowsservercore-ltsc2019` and copies published application files from `obj/Docker/publish` by default. Building or running this image requires a Docker host that supports compatible Windows containers.

The two Azure Pipelines definitions contain Docker image build steps on `ubuntu-latest`; they do not run application tests or publish the web project before the Docker build. Verify the agent's Windows-container support and that the expected publish output is available before relying on these pipelines.

## Before deploying

This repository contains sample database connection strings and startup code that creates a demonstration administrator account. Replace or remove sample values and credentials before deployment. The connection-selection code also writes full connection strings to the console, so remove or redact that logging before using real credentials.
