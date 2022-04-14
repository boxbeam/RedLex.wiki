Now that you're familiar with how to manipulate Tokens, it's time to realize that it's pretty tedious. Instead of doing that, you can work with a Parser. For this example, we'll define a simple subset of JSON which can only include lists, integers, and booleans.

To begin, let's write our BNF:

```
root ::= object
sep ::= [ \t\n]*
object ::= list | integer | boolean
integer ::= "-"? [0-9]+
boolean ::= "true" | "false"
list ::= "[" sep (object (sep "," sep object)*)? sep "]"
```

Now, we can write our code to create the Lexer:

```java
Lexer lexer = BNFParser.createLexer(Main.class.getResourceAsStream("/example.bnf"));
lexer.setUnnamedRule(CullStrategy.LIFT_CHILDREN);
lexer.setRetainStringLiterals(false);
lexer.setRuleByName(CullStrategy.DELETE_ALL, "sep");
lexer.setRuleByName(CullStrategy.LIFT_CHILDREN, "object");
```

We want to end up with no insignificant tokens, so we will drop all string literals and unnamed tokens, as well as deleting whitespace tokens and lifting the children of `object` tokens, which do nothing but wrap others. It's worth noting that the root token will be an `object` token even though we've told it to delete those by lifting their children, since the root token cannot be deleted.

To create a parser for this subset, we must exhaustively define rules to handle all token types it can encounter. This will be quite simple, since there are only three types to handle, plus the root `object` node, which will be handled simply by unwrapping the child value.

```java
Parser parser = Parser.create(lexer,
	ParserComponent.mapChildren("object", c -> c[0]),
	ParserComponent.mapString("integer", Integer::parseInt),
	ParserComponent.mapString("boolean", Boolean::parseBoolean),
	ParserComponent.mapChildren("list", c -> {
		List<Object> list = new ArrayList<>();
		Collections.addAll(list, c);
		return list;
	})
);
```

Here, we use `ParserComponent.mapString` to define a parser component which will handle a type by taking its String value and parsing that. We supply the function to parse, in this case `Integer.parseInt` for the `integer` token type and `Boolean.parseBoolean` for the `boolean` token type. Lastly, we use `mapChildren` for the list, since it is parsed using the results of its child objects. For this, all we need to do is convert the provided `Object[]` into a `List<Object>`, which can be done easily using `Collections.addAll`. Likewise, the `object` token only needs to be unwrapped to the first parsed child object (there will only ever be one). The result is a very clean and simple parser defined using basic functions to handle each type. The Parser will automatically combine these as needed, using the provided types to parse children of the `list` token.

Additionally, there is `ParserComponent.mapToken`, which can be used if you really do need to process the token as a whole. If you use this method or `mapString`, you don't need to define parsers for all of the sub-tokens, since these functions will parse the entire result from the given token regardless of its children.

For a full implementation of a JSON parser in RedLex, see [RedLex-JSON](https://github.com/Redempt/RedLex-JSON/blob/master/src/redempt/redlexjson/RedLexJSON.java), a complete JSON parser implemented in only 52 lines of code (not counting the bnf, whitespace, or imports).