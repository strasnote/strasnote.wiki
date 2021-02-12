## Database

- Custom file system database (store .md files on file system). We would still have DbContexts, but v1 would just read and write text files to the disk.
- Storage of metadata and tags etc. - if this is in a database, the user would lose that data if they moved system. Could store inside the file at the bottom or possible in some file metadata (can we do that?).
- Future consideration: have a 'proper' database layer between the file system files and the app. This will improve scalability and speed and would probably help with stuff like searching. We can just swap out the context implementations to introduce this.

## API

- .NET 5 Web API (REST)
- Swagger (OpenAPI) - https://devblogs.microsoft.com/aspnet/creating-discoverable-http-apis-with-asp-net-core-5-web-api/ 
- API versioning - https://www.hanselman.com/blog/aspnet-core-restful-web-api-versioning-made-easy & https://github.com/Microsoft/aspnet-api-versioning/wiki?WT.mc_id=-blog-scottha 
- Model validation: Fluent Validation

## Sync

- WebDAV? - e.g. https://github.com/skazantsev/WebDavClient
- FastRsyncNet - https://github.com/GrzegorzBlok/FastRsyncNet
- Encryption at rest - libsodium for .NET

## Unit Testing

- NSubstitute
- Fluent Assertions - xUnit?
- F#?
- Arrange / Act / Assert structure