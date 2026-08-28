# Build, test, and contribute

## Requirements

- .NET 10 SDK
- Git
- PostgreSQL only for manual database integration work; the normal unit-test suite does not require it

## Build and test Core

```bash
git clone https://github.com/KitchenPC/core.git KitchenPC-Core
cd KitchenPC-Core
dotnet restore src/core.slnx
dotnet build src/core.slnx --configuration Release --no-restore
dotnet test src/UnitTests/UnitTests.csproj \
  --configuration Release --no-build --no-restore
```

The solution builds `KitchenPC.Core`, `KitchenPC.DB`, and unit tests. Pull requests and pushes run the build/test workflow and create prerelease packages for validation.

## Run end-to-end samples

Clone [KitchenPC/Samples](https://github.com/KitchenPC/Samples) for:

- a database-free Terminal.Gui shopping list;
- a PostgreSQL database initializer;
- an ASP.NET Core, React, and TypeScript recipe application;
- backend and frontend tests.

The Samples README contains the current SDK, Node.js, Docker, and command details.

## Contribution guidance

- Open an issue for substantial behavior changes or compatibility questions.
- Add focused tests for fixes and public behavior.
- Preserve existing context semantics unless a breaking change is intentional and documented.
- Include async and cancellation behavior when extending database APIs.
- Measure startup/memory changes that affect capability indexes or the modeler graph.
- Never commit database credentials, production snapshots, or user recipe data.
- Update the Wiki and Samples when public setup or behavior changes.

## Releases

Version tags publish matching `KitchenPC.Core` and `KitchenPC.DB` packages. NuGet versions are immutable, so every release needs a new version:

```bash
git tag -a v1.1.0 -m "KitchenPC 1.1.0"
git push origin v1.1.0
```

Maintainers should confirm CI, package contents, symbols, README links, and both packages on NuGet before announcing a release.
