When you tokenize an input string, you will receive back a Token representing the root node of a token tree for the entire input. This can be a bit daunting at first, since it does make the information a bit more difficult to access. However, there are a variety of things you can do to simplify the process of processing this data.

The easiest way to visualize the structure of a Token is to print it. Printing a Token will show its name, its children, and the string contents of leaf nodes. Let's go back to our JSON specification and use it to look into how we might process JSON data after it has been tokenized:

```
root ::= object
sep ::= [ \t\n]*
object ::= boolean | null | string | decimal | integer | map | list
string ::= "\"" ("\\" [^] | [^"])* "\""
integer ::= [0-9]+
decimal ::= [0-9]+ "." [0-9]+
boolean ::= "true" | "false"
list ::= "[" sep (object ("," sep object)*)? sep "]"
map ::= "{" sep (mapEntry ("," sep mapEntry)*)? sep "}"
mapEntry ::= string sep ":" sep object
null ::= "null"
```

Now let's assume a Lexer for this format has already been instantiated. Let's see what happens when we try it on some basic JSON:

```java
String json = "[1, 2, 3]";
Token token = lexer.tokenize(json);
System.out.println(json);
```

Here's what we get as output:

```
list {'[ [[], sep [], (unnamed) {(unnamed) {integer {null [1]}, (unnamed) {(unnamed) {(unnamed) {', [,], sep {(unnamed) {null [ ]}}, integer {null [2]}}, (unnamed) {', [,], sep {(unnamed) {null [ ]}}, integer {null [3]}}}}}}, sep [], '] []]}
```

Well that's not very easy to work with. The first thing you might notice is that there's a lot of unnamed tokens in here. When you define a format like this, there are a lot of tokens that you didn't explicitly define that get put in there anyways. This causes your Token tree to be deeply-nested with a lot of tokens you don't care about. There's an easy way we can fix this, using `Token#cull`.

`Token#cull` recursively walks the Token tree, removing tokens that meet certain criteria in specific ways. To help reduce the clutter, let's first get rid of the unnamed tokens:

```java
token.cull(TokenFilter.removeUnnamed(CullStrategy.LIFT_CHILDREN));
```

`TokenFilter.removeUnnamed` creates a token filter that removes unnamed tokens using the given strategy. In this case, we're telling it to remove unnamed tokens by replacing them with their children in the parent node. Now our output looks like this:

```
list {'[ [[], sep [], integer [1], ', [,], sep [ ], integer [2], ', [,], sep [ ], integer [3], sep [], '] []]}
```

That's a lot better, but there's still a fair bit of clutter. We don't need those literals, like the commas, and we don't need the whitespace. We can remove these by applying two more filters:

```java
token.cull(TokenFilter.removeUnnamed(CullStrategy.LIFT_CHILDREN),
                TokenFilter.byName(CullStrategy.DELETE_ALL, "sep"),
                TokenFilter.removeStringLiterals());
```

Now, we are removing unnamed tokens, removing tokens named `sep`, and removing tokens which are string literals. You'll notice that string literal tokens are named by placing a single quote `'` before the contents of the literal string they match. Here's what our token tree looks like now:

```
list {integer [1], integer [2], integer [3]}
```

Much better! We basically have the raw data in an easy format, and now we can start writing some code to process this JSON. For the sake of this tutorial, we will only look at parsing lists, strings, and integers here.

First, we can start by defining a method that will extract the meaningful data from a given token. It has to be able to handle all of the JSON types we want to support, so let's start with integers.

```java
    public static Object parseJSON(Token token) {
        switch (token.getType().getName()) {
            case "integer":
                return Integer.parseInt(token.getValue());
        }
    }
```

We can simply switch on the name of the token's type. In this case, our integers are simply called `integer`. We can get the string value of a token using `getValue()`, so we can now easily convert it to an int using Integer.parseInt.

Next, let's handle lists:

```java
            case "list":
                List<Object> list = new ArrayList<>();
                for (Token child : token.getChildren()) {
                    list.add(parseJSON(child));
                }
                return list;
```

Here, it's also really easy. The List token itself doesn't hold any important data, but its children do. Each child of the `list` token represents an entry in the list, since we cleaned up all of the other tokens. So now we can simply parse each of the children as JSON and add them to the list, then return it.

Lastly for this guide, let's focus on strings. Strings are a special case because they turn out to be more complicated than you'd expect. To demonstrate this, let's show the output of the string tokens `"abc"` and `"abc\"def"`.

```
string ["abc"]
string ["abc\"def"]
```

These are about what you'd expect, but we have a bit of an issue. You can cut off the first and last character to get only the string contents, but you still need to handle escape sequences. To fix this, we're going to go back to our BNF and change the definition of a string:

```
string ::= "\"" (escapeSequence | [^"])* "\""
escapeSequence ::= "\\" [^]
```

Now we have defined `escapeSequence` as a named token, we'll be able to find it in the tokens much more easily. Let's see our string token with that escape sequence now:

```
string {escapeSequence [\"]}
```

It seems strange, but the reason it looks like this is because the parts of the string that weren't escape sequences were also unnamed tokens, so they got culled. Since the `string` token isn't a leaf node, it doesn't display its value in the String output (don't worry, though - it's still the same!). We're going to want to define string characters as named tokens, too:

```
string ::= "\"" (escapeSequence | strChar)* "\""
escapeSequence ::= "\\" [^]
strChar ::= [^"]
```

Now with this, let's see our string token one more time:

```
string {strChar [a], strChar [b], strChar [c], escapeSequence [\"], strChar [d], strChar [e], strChar [f]}
```

Much better! This is a bit cluttered, but we'll fix that pretty easily. All we need to do is process the escape sequences, then convert it back to its normal format. To do this, let's define a new method to specifically handle string tokens, which will replace escape sequences with their proper values:

```
    public static String processString(Token string) {
        for (Token esc : string.allByName(TraversalOrder.SHALLOW, "escapeSequence")) {
            String value = null;
            char c = esc.getValue().charAt(1);
            switch (c) {
                case 'n':
                    value = "\n";
                    break;
                case 't':
                    value = "\t";
                    break;
                default:
                    value = "" + c;
                    break;
            }
            esc.setValue(value);
        }
        return string.joinChildren("");
    }
```

First, we get all of the children of the string token that have the name `escapeSequence`. We use the `SHALLOW` traversal order, since the string token's children won't have any of their own children. Now, for each of these, we get the second character of the escape sequence - the character after the `\` - and we switch on it to determine what to set the escape sequence's value to. Manipulating the value of a token's children won't change its own value, but you can use the `joinChildren` method to join its children's values, or `joinLeaves` to join the values of its leaf nodes. Let's take a look at the output string for `"abc\"def"` now:

```
abc"def
```

Perfect! Since the quotation marks surrounding the string were defined as string literals and weren't named tokens, they had been removed already and were not included when `joinChildren` was called. Now we can add this to our switch:

```
    public static Object parseJSON(Token token) {
        switch (token.getType().getName()) {
            case "integer":
                return Integer.parseInt(token.getValue());
            case "list":
                List<Object> list = new ArrayList<>();
                for (Token child : token.getChildren()) {
                    list.add(parseJSON(child));
                }
                return list;
            case "string":
                return processString(token);
        }
        return null;
    }
```

And just like that, we have a JSON parser capable of handling lists, integers, and strings. For a full implementation, see [RedLex-JSON](https://github.com/Redempt/RedLex-JSON/blob/master/src/redempt/redlexjson/RedLexJSON.java), a complete JSON parser implemented in only 63 lines of code (not counting the bnf, whitespace, or imports).