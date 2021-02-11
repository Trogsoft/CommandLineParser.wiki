Operations are single actions which are part of a verb.  The simplest way to define an operation is like this:

```c#
[Operation]
public int MyMethod() 
{
}
```

This can then by called at the command line like this:

```
command verb mymethod
```

## Default Operations

If a verb has a single operation that you don't want the user to have to specify, you can do so by specifying the `isDefault` parameter on the `Operation` attribute.

```c#
[Operation(isDefault: true)]
public int MyMethod() 
{
}
```

The user can then run just this:

```
command verb
```

## Names different than the method name

To give an operation a name other than the method name, use:

```c#
[Operation("myoperation")]
public int MyMethod() 
{
}
```

Currently, both ways of referring to the operation will work.

```
command verb myoperation
command verb mymethod
```


