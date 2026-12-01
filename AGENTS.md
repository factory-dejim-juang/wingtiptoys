# AGENTS.md

Guidance for AI coding agents (such as Factory Droid) and humans working in this repository.

## Project summary

Wingtip Toys is a legacy ASP.NET Web Forms sample store on .NET Framework 4.5.2, using Entity Framework 6, ASP.NET Identity/OWIN, and Steeltoe configuration for Cloud Foundry. See `README.md` for features, setup, and database configuration.

## Layout

- `WingtipToys/WingtipToys.sln`: Visual Studio solution.
- `WingtipToys/WingtipToys/`: the only project.
  - `*.aspx` / `*.aspx.cs` / `*.aspx.designer.cs`: page markup, code-behind, and generated control declarations.
  - `Logic/`: cart (`ShoppingCartActions.cs`), roles (`RoleActions.cs`), PayPal (`PayPalFunctions.cs`), and error logging.
  - `Models/`: EF models, `ProductContext`, and `ProductDatabaseInitializer` (seed data).
  - `Helper/CFHelper.cs`: reads `VCAP_SERVICES` to build connection strings.
  - `App_Start/`: routing, bundling, Identity, and configuration setup.
- `azure-pipelines.yml`, `azure-pipelines-1.yml`: Docker image build pipelines.
- `.github/workflows/droid*.yml`: Factory Droid automated PR review and `@droid` responses.
- `.factory/`: project skills and custom droids for agents.

## Build and validation

- The app builds only on Windows with Visual Studio or MSBuild and the .NET Framework 4.5.2 targeting pack: `nuget restore WingtipToys/WingtipToys.sln` then `msbuild WingtipToys/WingtipToys.sln /p:Configuration=Release`.
- There is no test project. On macOS or Linux you cannot compile this project, so say so in your report instead of claiming a build passed.
- When you cannot build, validate by review: confirm every control referenced in code-behind exists in the matching `.aspx` (and its `.designer.cs`), that new files are listed in `WingtipToys.csproj` (`<Compile Include>` / `<Content Include>`), and that XML config files stay well-formed (`xmllint --noout <file>`).
- Validate YAML changes to workflows and pipelines with a YAML parser before committing.

## Conventions

- Match the surrounding file's style. Many files in `Logic/` use 2-space indentation; most generated pages use 4 spaces.
- Keep `.aspx`, `.aspx.cs`, and `.aspx.designer.cs` in sync when adding or renaming server controls.
- Register new source and content files in `WingtipToys.csproj`; the old-style project does not glob files.
- Use the existing `ProductContext` / `ApplicationDbContext` and dispose contexts (`using`) as the surrounding code does.

## Safety rules

- Never commit real connection strings, passwords, PayPal credentials, or Cloud Foundry service credentials. `Web.config`, `RoleActions.cs`, and `PayPalFunctions.cs` already contain sample values; do not add more.
- Do not add code that logs connection strings or credentials. Existing console logging of connection strings is a known issue (see `README.md`).
- Do not modify or regenerate the `.mdf` / `.ldf` files in `App_Data/`.
- `ProductDatabaseInitializer` can drop and recreate the catalog database. Treat changes to models or the initializer as data-affecting and call them out in the PR.

## Agent workflows

- Pull requests get an automatic Droid code and security review (`.github/workflows/droid-review.yml`).
- Mention `@droid` in an issue, PR, or review comment to ask Droid for help (`.github/workflows/droid.yml`).
- Both workflows need a `FACTORY_API_KEY` repository secret (create a key at https://app.factory.ai/settings/api-keys) and the Factory Droid GitHub App.
- Locally, use the `/review-webforms-change` skill before opening a PR, and delegate security-sensitive diffs to the `webforms-security-reviewer` droid.
