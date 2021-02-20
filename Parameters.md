Parameters are passed from the command line into an operation method.  Unless you specify otherwise, parameters work by convention.  For example:

```c#
[Operation]
public int TestMethod(int a, string b) 
{
}
```

Calling this at the command line can be achieved like this:

```
command myverb testmethod -a 15 -b test
```

Both the `a` and `b` parameters will be considered mandatory.  You can give them a default value to change this behaviour.

```c#
[Operation]
public int TestMethod(int a, string b = "test") 
{
}
```

At the command line:

```
command myverb testmethod -a 15
```

Parameters with names longer than one character are accessible with two hyphens, as shown below.

```c#
[Operation]
public int TestMethod(int aNumber, string b = "test") 
{
}
```

```
command myverb testmethod --anumber 15
```

## Specifying Parameter Behaviour

If you don't want to use the implicit behaviour described above, you can use the `[Parameter]` attribute.  This should be placed on the method, not the parameter, and you can use multiple -- one per parameter.

```c#
[Operation]
[Parameter('n',"name", IsRequired = true, HelpText = "Enter your name")]
[Parameter('a',"age", IsRequired = true, HelpText = "Enter your age")]
public int MyMethod(string name, int age) 
{
}
```

The above lets you use either `-n` or `--name` to access the `name` parameter, which isn't possible using the implicit system.  You can also specify if parameters are required and also specify help text.  Either the shortname or longname must match the actual parameter name.

## Parameter Types

Parameters can be any of the following types:

* int/long/decimal/float/double
* bool
* string
* enums
* [resolvable types](Type-Resolution)
* lists of the above (see below)
* [models](Models)

Boolean parameter types do not need a corresponding value.  They are assumed false if not specified, and true if specified.

### Enums

You can use Enum types by specifying the string representation of a value at the command line.

```c#
[Operation]
public int MyMethod(MyEnum e) 
{
}

public enum MyEnum 
{
  EnumValueA,
  EnumValueB,
  EnumValueX
}
```

```
command myverb mymethod -e enumvaluex
```

If the value specified is not valid in the enumeration, the method will not be executed.

### Lists

You can also use Lists of primitives, strings, enums or resolvable types.

```c#
[Operation]
public int MyMethod(List<string> options) 
{
}
```

This can be called as follows

```
command myverb mymethod --options "a b c"
```

By default, a space is the delimiter.  You can change this by using explicit parameterisation.

```c#
[Operation]
[Parameter("options", ListSeparator = ",")]
public int MyMethod(List<string> options) 
{
}
```

Then this can be called using the following:

```
command myverb mymethod --options a,b,c
```

## Positional Parameters

If you want your parameters to come in a set order and not be named, you can use positional parameters.  For example

```c#
[Operation]
[Parameter("path", Position = 0)]
public int MyMethod(string path, string filename) 
{
}
```

This can be called as follows:

```
command myverb mymethod "/path/to/something" --filename "test.txt"
```
