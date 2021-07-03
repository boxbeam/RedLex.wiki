## Intro
Here, we will learn how to define structures commonly seen in data, and break down how you can approach representing them with RedLex BNF.

## Integers
Of all the common data formats, integers are the most well-known and easiest to represent. It can be done like this:

```
integer ::= [0-9]+
```

This defines an integer as a digit from 0 to 9, any number of times (but at least once).

## Decimals

Decimals can be a bit tricky, since `1` can still count as a decimal number, but it also has to accept `1.0`. This is how we might represent a decimal number, using our previous definition of an integer:

```
decimal ::= integer ("." integer)?
```

Here, we define a decimal as an integer, optionally followed by a period and then another integer. This will accept `1.0` and `1`, but won't accept `1.`.

## Strings
Strings are especially tricky, since they need to be denoted by quotation marks, but quotation marks also must be usable within the string as long as they are escaped. We can use a few tricks here to represent a string:

```
string ::= quote (escapeSequence | notQuote)* quote
notQuote ::= [^"]
escapeSequence ::= "\\" [^]
quote ::= "\""
```

Let's start simply. The `quote` token defines a literal quotation mark. The `escapeSequence` token matches a literal backslash, followed by any character. Then, we define `notQuote` to be any character that is not a quotation mark.

Now, we define a string as a quotation mark, followed by any number of escape sequences *or* characters that are not quotation marks, then ended by a quotation mark.

There are a lot of things here that are pretty particular. Firstly, it's important to note that the escape sequence is the first choice. The token listed first in a list of choices will always attempt to match first, which is important since a backslash is not a quotation mark, and would otherwise be consumed by the `notQuote` token. Placing it first allows it to take priority in the case there is an escape sequence.

The second thing worth noting is that we can't just match any character any number of times. If you were to write `[^]+`, matching any number of character unlimited times, it would unconditionally consume the rest of the input. This is because all repeating modifiers are greedy, meaning they will try to match as many times as possible. Escape sequences allow the user to input literal quotation marks within the string, so any quotation mark that is not in an escape sequence must indicate the end of the string.

## Delimited Lists
Another common format is lists delimited by something - frequently commas. It can be a little strange, but it's not hard to represent this either. Here's how we might define a comma-separated list of strings, using our string definition above:

```
delim ::= "," " "?
stringList ::= string (delim string)*
```

This defines the delimiter as a comma optionally followed by a space, so `"a","b"` and `"a", "b"` would both work. It then defines a string list as a string, then a delimiter followed by a string any number of times, including 0. This also does mean that a string list must have at least one string. If you wanted to define it as a list, surrounded by square brackets, which could also be empty, you might do this:

```
strings ::= string (delim string)*
list ::= "[" strings? "]"
```

This will allow `[]` to be a valid list.

To learn more, read on about [Defining JSON](https://github.com/Redempt/RedLex/wiki/Defining-JSON)