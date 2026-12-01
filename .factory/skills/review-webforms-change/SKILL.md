---
name: review-webforms-change
description: Check a Wingtip Toys change for Web Forms consistency, project registration, configuration, and data-safety problems before committing or opening a PR. Use when the diff touches .aspx, .cs, .config, .csproj, or Models files in this repository. NOT for workflow-only or documentation-only changes.
allowed-tools:
  - Read
  - Grep
  - Glob
  - Execute
---

# Review a Wingtip Toys change

This project cannot be compiled outside Windows, so this checklist stands in for the build where needed. Report each check as passed, failed, or not applicable, with file and line references.

## 1. Collect the diff

Run `git diff --name-status <base>...HEAD` (or `git diff --staged --name-status` for uncommitted work) and read every changed file in full.

## 2. Page triplets stay in sync

For each changed `X.aspx`, `X.aspx.cs`, or `X.aspx.designer.cs` (also `.ascx` and `.Master`):

- Every `runat="server"` control with an `ID` in markup has a matching field in the designer file, with the same type (for example `asp:GridView` maps to `System.Web.UI.WebControls.GridView`).
- Every control or event handler used in code-behind exists in markup (`OnClick="Handler"`, `SelectMethod="Method"`, `ItemType="..."`).
- The `Inherits` and `CodeBehind` attributes in the `<%@ Page %>` directive still match the class and file name.

## 3. Project registration

`WingtipToys/WingtipToys/WingtipToys.csproj` does not glob files. Every added `.cs` file needs a `<Compile Include>`, designer files need `<DependentUpon>`, and new pages, scripts, styles, and images need `<Content Include>`. Removed or renamed files must be removed from the project too. Check with `rg -n "<file name>" WingtipToys/WingtipToys/WingtipToys.csproj`.

## 4. Configuration

- Run `xmllint --noout` on every changed `.config`, `.csproj`, or `.sln`-adjacent XML file.
- Changes to `Web.config` connection strings must keep the `WingtipToys` and `DefaultConnection` names, which `ProductContext`, `ApplicationDbContext`, and `CFHelper` depend on.
- New Cloud Foundry service names must match what `Helper/CFHelper.cs` callers look up (`wingtiptoysdb`, `wingtiptoysuserdb`).

## 5. Data and secrets

- Flag any change to `Models/` or `ProductDatabaseInitializer.cs`: the initializer can drop and recreate the catalog database.
- Flag real-looking credentials, connection strings, or PayPal keys, and any new logging of connection strings or user data.
- Cart and checkout code (`Logic/ShoppingCartActions.cs`, `Checkout/`) must keep prices server-side: never trust a price or total posted from the browser.
- Admin-only pages stay under `Admin/` and its `Web.config` authorization rule.

## 6. Report

Summarize findings by severity (blocking, should fix, note), then state plainly that the solution was not compiled unless you ran MSBuild on Windows. For security-sensitive diffs, also delegate to the `webforms-security-reviewer` droid.
