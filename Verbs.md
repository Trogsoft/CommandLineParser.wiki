Verbs are groups of operations.  You must give a verb a name which can be used to reference it on the command line.

```c#
[Verb("myverb")]
public class MyVerb : Verb  // you must also inherit from the Verb class
{
}
```

This can be accessed at the command line using `myverb`.  This should be a single word.

## Help Text

You can specify help text as part of the verb declaration like this:

```c#
[Verb("myverb", HelpText = "Provides access to some operations")]
public class MyVerb : Verb 
{
}
```

When you then call the command with no parameters, you will see something like this:

```
> command
No arguments passed.

Help

Usage:
  command verb [action] [parameters]

Possible verbs:

  myverb  Provides access to some operations

For more specific help, try: tester help verb
```