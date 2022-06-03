This format is used for the grammar in this language.

## Tokens
Tokens are a type of definition, which are roots of parsing, and cannot be invoked.

For example
```zld
tok Example thing
```

Token `Example` will only work if there is `thing` otherwise there will be a parsing error, unless there is a different token which fulfills the requirements.

Like
```zld
tok Example1 abc
tok Example2 def
```

And then using it with a file that has
```
abc abc def
```

will return tokens `Example1 Example1 Example2`

## Defintions
While tokens are the root, definitions are used by tokens and other definitions.

```zld
def abc thing
```

and then using
```
thing
```
in a file will not work, because it is not a token.

There are also flags for definitions like `inline`, `keyword`, `chars`, `clean`, `merge`, `error`.
If you use these flags, then they must be in that order.

### `inline` flag
This flag means that anything in this definition will be inlined into the definition that uses this defintion.

Example
```zld
def inline thing cool
tok abc $thing
```
and
```
abc cool
```

will give you tokens `abc` and `cool` instead of `abc`, `thing{cool}`

### `keyword` flag
Any word declared in a definition with this flag must be a keyword added by code

### `chars` flag
Anything in this definition will get converted to a single string.

Example
```zld
def test a b
```
will just give `a b` instead of `a` and `b`

### `clean` flag
This defintiion will always return nothing, good for implementing whitespace.

### `merge` flag
Same as the `inline` flag, but only inline if there is one element.
This flag will also merge multiple definitions if the definition is the same type

### `error` flag
This flag changes how the data is parsed. The format for data is `message </> tokens`.
If the definition with the error flag is called then it first checks the tokens, if it succeeds then it throws an error with the location of the last token parsed and the `message`.

### Multi line
You can put tokens and definitions on multiple lines by doing
```
def example:
  abc
  def
```

Which means there must be `:` at the end of the definition and next lines must have atleast one space.

## Special tokens in zld

### Character `$`
This character is used to use another definitions in the current token/definition.

For example
```zld
def a thing
tok abc $a
```
The token `abc` will use the definition `a`, which means `abc` requires `thing`, this can be used with multiple definitions.

### Characters `[]`
Anything between `[` and `]` means it's optional.

For example
```zld
def a thing [ maybe ]
tok abc $a
```
The token `abc` might have `thing` or `thing`, `maybe`.

### Characters `{}`
Anything between `{` and `}` means that it can repeat.

For example
```zld
tok abc maybe { thing }
```
The token `abc` might `maybe` and any amount of `thing`.

### Characters `<>`
These characters will only work if the flag `chars` is used.
Anything between `<` and `>` means that it's just raw characters.

You can also add `^` on the beginning of the character sequence to make it match anything but these characters.

For example you can do
```zld
def chars AlphaNumeric <a-zA-Z0-9>
tok input $AlphaNumeric
```

This will match anything that has `a-zA-Z0-9` characters, once, as there is no repeating.

To make it match multiple characters do

```zld
def chars AlphaNumeric <a-zA-Z0-9> { <a-zA-Z0-9> }
tok input $AlphaNumeric
```

And now it will match one or more characters

## Installing in Maven

You can use it in your own projects by using my maven repository, and then putting a dependency on `zprol-parser` which has `ZldParser` and `Parser`

Repository
```xml
<repositories>
    <repository>
        <id>epicpix</id>
        <name>EpicPix</name>
        <url>https://maven.epicpix.ga/releases/</url>
    </repository>
</repositories>
```

And the dependency
```xml
<dependencies>
    <dependency>
        <groupId>ga.epicpix</groupId>
        <artifactId>zprol-parser</artifactId>
        <version>1.0.2</version>
    </dependency>
</dependencies>
```

## Api Usage

To import the parser do
```java
import ga.epicpix.zprol.parser.Parser;
import ga.epicpix.zprol.parser.zld.ZldParser;
```
which will import the required classes.

To load the `.zld` file do
```java
ZldParser.load("filename", "<contents>");
```
The filename is just for displaying errors, which means it doesn't have to be the actual filename.

If you want to load the `.zld` contents from a file you can do
```java
ZldParser.load("example", java.nio.file.Files.readString(new java.io.File("example.zld").toPath()));
```

To parse a file using the grammar file do
```java
var tokens = Parser.tokenize(new java.io.File("filename"));
```
Replace `filename` with the actual file.

The method returns an `ArrayList<Token>`, you can also generate a `.dot` file using
```java
java.nio.file.Files.writeString(new java.io.File("example.dot").toPath(), Parser.generateParseTree(tokens));
```