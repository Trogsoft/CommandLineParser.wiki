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

```
[Operation]
[Parameter('n',"name", IsRequired = true, HelpText = "Enter your name")]
[Parameter('a',"age", IsRequired = true, HelpText = "Enter your age")]
public int MyMethod(string name, int age) 
{
}
```

The above lets you use either `-n` or `--name` to access the `name` parameter, which isn't possible using the implicit system.  You can also specify if parameters are required and also specify help text.
