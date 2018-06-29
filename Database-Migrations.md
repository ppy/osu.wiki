```bash
dotnet ef migrations add MyNewMigrationName \
 --project osu.Game \
 --startup-project osu.Desktop \
 --framework netcoreapp2.1 \
 --verbose
```