## Intro
Now that you know about the types of basic tokens, it's time to start doing interesting things with them. You can use modifiers on tokens and chain them together to match much more complicated formats than just single characters or strings.

## Chaining Tokens
The easiest way to combine tokens is to make one token come after another. Example:

```
letterNumber ::= letter digit
digit ::= [0-9]
letter ::= [a-z]
```

In this case, we define three tokens. `digit` will match any character from 0 to 9, `letter` will match any character from a to z, and `letterNumber` will match a letter followed by a digit. You can chain any number of tokens together like this.

## Repeating Tokens
There are a few ways to make a token repeat as many times as possible. You can either make a token match at least once, but as many times as possible, or zero to unlimited times. To make a token match one to unlimited times, use the `+` modifier:

```
letter ::= [a-z]
word ::= letter+
```

This defines a word as any number of letters, but at least one. You could also define it to allow taking 0 characters using `*`:

```
letter ::= [a-z]
word ::= letter*
```

This will match any number of letters, including 0.

You can also use a quantifier to signify exact amounts to match.

```
letter ::= [a-z]
word ::= letter{,4}
```

This will match any number of letters from 0 to 4.

```
letter ::= [a-z]
word ::= letter{1,40}
```

This will match any number of letters from 1 to 40.

```
letter ::= [a-z]
word ::= letter{2,}
```

This will match any number of letters past two.

## Optional Tokens
Optional tokens are tokens which will try to match if possible, but will be ignored if they are not present. It's common to want to allow whitespace, but not require it. To make a token optional, you can simply use `?`:

```
sep ::= " "?
```

This defines the `sep` token as an optional space. It can be there, but it doesn't have to in order for the format to work.

## Not Tokens
Negating a token ensures that the following text does *not* match the given token(s). It can be done by prepending `!`:

```
word ::= [a-z]+
lastWord ::= word !" "
```

This defines `lastWord` as a word which is not followed by a space.

## Choice Tokens
It's common for a format to allow any number of things to be in any number of places. To allow choices between tokens, simply separate them with `|`:

```
letter ::= [a-z] | [A-Z]
word ::= letter+
```

This allows you to define a letter as a lowercase *or* uppercase letter, and a word as any number of these letters chained together.

## Nested Statements
You can define much more complicated statements much more simply using parenthesis. Anything within parenthesis is treated as a single token, and modifiers can also be used on parenthetical statements:

```
word ::= ([a-z] | [A-Z])+
```

This defines `word` as any number of lowercase or uppercase characters, using only one line.

To learn more, read on about [Defining Common Structures](https://github.com/Redempt/RedLex/wiki/Defining-Common-Structures)