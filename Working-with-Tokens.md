When you tokenize an input string, you will receive back a Token representing the root node of a token tree for the entire input. This can be a bit daunting at first, since it does make the information a bit more difficult to access. However, there are a variety of things you can do to simplify the process of processing this data.

The easiest way to visualize the structure of a Token is to print it. Printing a Token will show its name, its children, and the string contents of leaf nodes. Let's go back to our JSON specification and use it to look into how we might process JSON data after it has been tokenized:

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