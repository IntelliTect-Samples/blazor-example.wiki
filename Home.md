Welcome to the blazor-example wiki!

## Lunch & Learn Points
- Client's choices and strategy
- Blazor pitfalls
  - Snippets (and some other context menus) don't appear in Blazor code blocks the same as other C# code. Might be another compelling reason to split out the @code blocks into companion .cs files
- Show magic of how `EventCallback<T>` gets converted into either an async or sync method call
- Talk to Casey, Grant, Brian

## Design considerations

- Using Blazor WASM
- Dotnet 6 [Minimal API](https://docs.microsoft.com/en-us/aspnet/core/tutorials/min-web-api?view=aspnetcore-6.0&tabs=visual-studio)
  - [.Net 7 Preview 1](https://devblogs.microsoft.com/dotnet/asp-net-core-updates-in-net-7-preview-1/)
- [Material Design](https://github.com/Material-Blazor/Material.Blazor) for style and components
- Blazor functional tests - phase 2 for Lunch & Learn
- Unit tests? Yes please - [bUnit](https://bunit.dev/)

## App Ideas
- Recipe keeper
- Podcast app
- Good arch examples here: https://github.com/dotnet-architecture/eShopOnWeb

## Persistence layer
- No-SQL? CosmosBD? MongoDB?  Firebase?
- Swagger generator for Blazor client?


## Hosting considerations
- Azure?
- AWS? Static website hosted in an s3 bucket...
