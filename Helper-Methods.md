The Verb class from which all verbs inherit has the following helper methods:

## WriteTextBlock

This writes a text block to the console output, wrapping it nicely.  It will begin on the current horizontal position of the cursor, and each subsequent line will start at that same horizontal position, for example:

```c#
Console.Write("           ");
WriteTextBlock("Lorem ipsum dolor sit amet, consectetur adipiscing elit. Quisque non magna risus. Integer vestibulum lobortis sapien ut cursus. Maecenas vestibulum felis suscipit felis pretium molestie. Proin in sagittis magna. Quisque turpis massa, tempus nec dolor sit amet, sagittis volutpat enim. Vestibulum tempor consectetur orci in gravida. Curabitur auctor tortor et sapien hendrerit bibendum. Cras lobortis et nibh vitae hendrerit. Vivamus enim libero, sollicitudin id lacus sit amet, lacinia hendrerit leo.");
```

This begins 11 characters in because of the initial `Console.Write()` call, and the output will look like this.

```
> command
           Lorem ipsum dolor sit amet, consectetur adipiscing elit. Quisque non
           magna risus. Integer vestibulum lobortis sapien ut cursus. Maecenas vestibulum
           felis suscipit felis pretium molestie. Proin in sagittis magna. Quisque
           turpis massa, tempus nec dolor sit amet, sagittis volutpat enim. Vestibulum
           tempor consectetur orci in gravida. Curabitur auctor tortor et sapien
           hendrerit bibendum. Cras lobortis et nibh vitae hendrerit. Vivamus enim
           libero, sollicitudin id lacus sit amet, lacinia hendrerit leo.
```

By default, the wrap occurs no later than the 80th character, but this can be adjusted by passing a desired maximum width as the second parameter of `WriteTextBlock()`.