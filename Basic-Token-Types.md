## Intro
RedLex is equipped to parse a specialized variant of BNF with a few nice abstractions. BNF is a format which can describe the grammar of any format. Every format can be broken down into a series of tokens which can be used to more easily represent and process the data. Each token has a type, and can have children depending on their type. This wiki page details all of the basic token types.

To define a token in BNF, you simply type its name, followed by ::= and what it should be equal to.

## String
A String is the simplest type of token. It matches a literal string value, and can be defined using quotation marks. Example:

```
hello ::= "hello!"
```

In this example, the token `hello` will match the literal text `hello!` in an input.

You can also prefix a string with `i` to indicate that it is case-insensitive. Example:

```
hello ::= i"hello!"
```

This will match the literal text `hello!`, just like the previous example, but will also match `HELLO!`, `hElLo!`, and all other permutations of capitalization.

## Character Group
A Character Group is a type of token which matches any character in a group, and can be defined similarly to regex. Example:

```
letter ::= [a-z]
```

In this example, the token `letter` will match any character from lowercase a to lowercase z.

You can also invert a Character Group by putting a caret in front:

```
notLetter ::= [^a-z]
```

This token will match any character which is not in the group.

## Character Set
A Character Set token is very similar to a Character Group, but has you list out all of the individual characters it can match. Example:

```
whitespace ::= [ \t\n]
```

This token will match a literal space, tab, or newline. Similarly to a Character Group, you can negate it using a caret:

```
notWhitespace ::= [^ \t\n]
```

This token will match any character that is not a literal space, tab, or newline.

## End of File
The last type of basic token is the End of File token, which matches the end of the input. Example:

```
end ::= <eof>
```
Here, the `end` token will only match the end of the input string.

## Comments
Any line starting with `#` will be entirely ignored. Example:

```
# This is a comment!
name ::= "name"
```

This concludes the introduction to the basic token types, read on about [Combining Tokens](https://github.com/Redempt/RedLex/wiki/Combining-Tokens) to learn more.