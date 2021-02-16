The following are the built in type resolvers.  Notes about some of them are at the bottom.

* DateTime
* Decimal
* Uri
* Guid

## DateTime

`DateTimeResolver` uses `DateTime.TryParse()` to resolve a date/time from a string.  See [Microsoft's documentation](https://docs.microsoft.com/en-us/dotnet/api/system.datetime.tryparse?view=net-5.0#System_DateTime_TryParse_System_String_System_DateTime__) on this method to determine its capabilities.