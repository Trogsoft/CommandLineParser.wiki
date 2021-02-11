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

## Specifying Parameter Behaviour

