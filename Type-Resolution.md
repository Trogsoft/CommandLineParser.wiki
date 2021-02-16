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

You can use this as follows:

```
command myverb datetime --time "2021-02-15 11:41:22"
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

The `TypeResolver<T>` base class has the following helper methods for creating the result for the `Resolve()` method.

* `InvalidValue()` - use to indicate the value was not a valid format.
* `UnsupportedValue()` - use to indicate the value was not supported.
* `Failed()` - use to indicate some other kind of failure.
* `Success(T)` - use to indicate success, and to return the result to the parser engine.
