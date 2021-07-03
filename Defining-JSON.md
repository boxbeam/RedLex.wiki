JSON is a very common, and relatively simple, format. In this page, we will define JSON piece by piece.

We can use our string, integer, and decimal definitions from before:

```
string ::= "\"" ("\\" [^] | [^"])+ "\""
integer ::= [0-9]+
decimal ::= [0-9]+ "." [0-9]+
```

We can also define a boolean and null very easily:

```
boolean ::= "true" | "false"
null ::= "null"
```

Now, one thing that is tricky here is that we have to define what a list and a map are, but they can also contain other lists or maps. But don't worry, self-reference is perfectly allowed. To do this, we will want to preemptively define an `object` type which can match any of the valid JSON types, including the `map` and `list` types which we haven't defined yet:

```
object ::= boolean | null | string | decimal | integer | map | list
```

While the order is largely unimportant here, it *is* important that `decimal` comes before `integer` - remember, whichever appears first will try to match first, so if you have `1.5`, and `integer` appears first in the choice list, it will attempt to match with `integer` first, which successfully matches `1` and leaves `.5` unaccounted for, likely causing an error.

Now that we've defined what an object is, we can define `list` - a comma-separated list of objects.

```
sep ::= [ \t\n]*
list ::= "[" sep (object ("," sep object)*)? sep "]"
```

It's pretty dense, but let's break it down. `sep` is defined as a space, tab, or newline, any number of times, including zero. Essentially, it just allows us to make whitespace irrelevant. We then define a list as an opening square bracket followed optionally by the delimited list structure we have seen before: An object, optionally followed by any number of separators followed by objects, and the entire thing is optional so that `[]` is still a valid list.

Next, we will define a `map`, which is fairly similar:

```
mapEntry ::= string sep ":" sep object
map ::= "{" sep (mapEntry ("," sep mapEntry)*)? sep "}"
```

Here, we define a map entry as a string followed by a colon followed by any object. An example is `"a": 1`. This works since only strings are valid keys in JSON. After that, we define it virtually the same as a list, except using `mapEntry` instead of `object` for the delimited list and using curly brackets instead of square brackets.

Lastly, we define the root token as any object:

```
root ::= object
```

And we're done! The entire file looks like this:

```
root ::= object
sep ::= [ \t\n]*
object ::= boolean | null | string | decimal | integer | map | list
string ::= "\"" ("\\" [^] | [^"])+ "\""
integer ::= [0-9]+
decimal ::= [0-9]+ "." [0-9]+
boolean ::= "true" | "false"
list ::= "[" sep (object ("," sep object)*)? sep "]"
map ::= "{" sep (mapEntry ("," sep mapEntry)*)? sep "}"
mapEntry ::= string sep ":" sep object
null ::= "null"
```

It's dense, but we've defined the entire JSON format in just 11 lines.

To learn more, read on about [Working with a Lexer](https://github.com/Redempt/RedLex/wiki/Working-with-a-Lexer).