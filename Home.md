This is a command line argument parsing library that relies on classes and methods decorated with attributes to figure out what code to run.

The system operates using a combination of concepts known as Verbs, Operations and Parameters as well as convention.

```
command [verb] [operation] [-p parameter] [-p parameter] [...]
```

A simple command line program looks like this:

```c#
using System;
using Trogsoft.CommandLine;

namespace Command
{
    class Program
    {
        static int Main(string[] args)
        {
            var parser = new Parser();
            return parser.Run(args);
        }
    }
}
```

To specify a verb with one (default) operation and a single positional parameter, you can define it like this:

```c#
[Verb("greet")]
public class GreetingVerb : Verb 
{
   [Operation(isDefault: true)]
   [Parameter("name", Position = 0)]
   public int DefaultOperation(string name)
   {
      Console.WriteLine($"Hello, {name}.");
      return 0;
   }
}
```

You can call this using the following command line (assuming your project is called "command").

```
> command greet Dave
Hello, Dave.
```
