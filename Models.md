It is possible to use a class to contain your parameters instead of individual parameters.  These are known as models.  

Parameters inside models work in the same way as parameters on methods but the `[Parameter]` attribute, if specified, should be above each individual parameter in the model, as shown below.

Each parameter should be a property with a public getter and setter.  Properties without public setters will be ignored.

```c#
public class TestModel
{
    [Parameter('s',"start", IsRequired = true)]
    public int StartNumber { get; set; }

    [Parameter('e', "end", IsRequired = true)]
    public int EndNumber { get; set; }
}

[Operation("model")]
public int ModelAction(TestModel model)
{
    return model.EndNumber - model.StartNumber;
}
```

This can then be called using

```
command myverb model -s 3 -e 5
command myverb model --start 3 --end 5
```

## Types

Model property types can be primitives (`int`, `bool`, etc), `string`s, or [resolvable types](Type-Resolution), or Lists of any of these.

## Default Values

Default values in models can be specified either inline or in a constructor.  This will affect whether implicit model parameters are required or not.  For example

```c#
public class TestModel2
{
    public string StringWithDefault { get; set; } = "defaultValue"; // Not required
    public string StringWithoutDefault { get; set; } // Required
}
```

Call using

```
command myverb model --stringWithoutDefault "test string"
```
