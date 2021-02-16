If you want to use a type which is more complex than a primitive, enum, string or a list of one of these, then you need to use a type resolver.

Resolvers for the following types are built in:

* [DateTime](DateTimeResolver) (v0.1.162)

For other types, you will need to write a custom type resolver.

## Using a Type Resolver

Type Resolvers are detected and utilised automatically.  You can then use the types they resolve as parameters in Operation methods.  As of v0.1.162, you cannot use these types in Models yet.

```c#
[Operation("datetime")]
public int DateTimeaction(DateTime time)
{
    if (time.DayOfWeek == DayOfWeek.Monday) return 0;
    return 1;
}
```

## Writing a Type Resolver

Type Resolver can be written by inheriting from the `TypeResolver<T>` abstract class.

```c#
public class DateTimeResolver : TypeResolver<DateTime>
{
    public override ResolutionResult<DateTime> Resolve(string value)
    {
        if (DateTime.TryParse(value, out DateTime dt))
            return Success(dt);
        else
            return InvalidValue();
    }
}
```
