Once you have defined your format in a bnf file, you're ready to create your Lexer. However, there are a few things to note first.

For a Lexer to work, you must first ensure your bnf file has a token called `root`. This token is used to process an entire input, and if it's not present, the Lexer doesn't know what to do.

Additionally, you must avoid using undefined tokens or unconditional self-reference. In some cases, exceptions will be thrown, but in general, it may just cause the lexer to hang or error strangely. Things like this should be avoided:

`root ::= root`

`word ::= word "word"`

`letter ::= letter | [a-z]`

Now that we've cleared that up, time to create your Lexer! You can do it as simply as this:

```
Path pathToBNF = Paths.get("myFile.bnf");
Lexer lexer = BNFParser.createLexer(pathToBNF);
```

Once instantiated, a Lexer can tokenize input strings easily:

```
String input = "123";
Token token = lexer.tokenize(input);
```

Calling `tokenize` will, by default, attempt to consume the entire string using the tokens specified for the Lexer. If it is unable to, it will error.

The Token returned by this method will be the root node of the token tree, whose leaf nodes will collectively match the entire input. Processing a Token tree raw is one option, but there are a variety of tools which make it much easier.

To learn more, read on about [Working with Tokens](https://github.com/Redempt/RedLex/wiki/Working-with-Tokens)