# CFG: Parsing

### Terminology

* **Whitespace: (`' '`)** Any spacing character that separates tokens.
* **Comment: (`;`)** Text ignored by parser, lasts until end of line. (Treated as **Whitespace**)
* **Token:** Any group of **non-Whitespace/Comment** characters.
* **Property:** Information assigned to a name, consists of a **Key** and **Value**.
* **Key:** The name identifier of a **Property** or **Block**.
* **Value:** The text information associated with a **Property's** **Key**.
* **Block:** A special **Property** that contains other **Properties**. Usually described as the actual contents of said special **Property**.
* **Child:** Any **Property** or **Block** contained within another **Block**.
* **Parent:** The **Block** containing a child **Property** or **Block**.
* **Open Brace: (`{`)** Beginning of a **Block**. (**Block** property's children)
* **Close Brace: (`}`)** End of a **Block**. (**Block** property's children)
* **Namespace:** Another term to describe a **Block**, usually when discussing separation of information.
* **Depth:** The number of **Blocks** deep a **Property** is.
* **Root:** A **Property** or **Block** that is not contained within another **Block**. (**Depth** equals `0`)

<!--

* **Whitespace:** Any spacing character that separates tokens.
* **Comment:** Text ignored by parser, lasts until end of line. (Treated as **Whitespace**)
* **Token:** Any group of **non-Whitespace/Comment** characters.
* **Property:** Information assigned to a name, consists of a **Key** and **Value**.
* **Key:** The name identifier of a **Property** or **Block**.
* **Value:** The text information associated with a **Property's** **Key**.
* **Block:** A special **Property** that contains child **Properties**.
* **Child:** Any **Property** or **Block** contained within another **Block**.
* **Parent:** The **Block** containing a child **Property** or **Block**.
* **Open Brace:** Beginning of a **Block's** children.
* **Close Brace:** End of a **Block's** children.
* **Namespace:** Another term to describe a **Block**, usually when discussing separation of information.

-->

### Character Types

Rows are listed in the order that parsing occurs. First, all whitespace and comments are normalized, then tokens are parsed.

|Category|Characters|Notes|
|:-|:-|:-|
|Comment|`;`|**Whitespace** until **Newline**|
|Newline|`\n` &sup1;|End of `;` **Comments**|
|Whitespace|&zwj;`' '`, `\t`, `\n`, `\r` &sup1;|Required to separate tokens|
|Token|*any other char*|Including `{` and `}` characters|
|Open Brace|`{` &sup2;|Match **exactly**. Only if **Value** token of property|
|Close Brace|`}` &sup2;|Match **exactly**|

\[1\]: The characters listed are <kbd>Space</kbd>, <kbd>Tab&#x21C6;</kbd>, <kbd>Enter&#x21B2;</kbd>, and a second character created by <kbd>Enter&#x21B2;</kbd>.

\[2\]: Open and Close Braces can only be matched **exactly**, the full token must consist of only this one character.

### Token Types

Rows are listed in the order that parsing occurs.

|Token      |Notes   |
|:----------|:-------|
|Close Brace|Matched at any time, does not affect **Key**/**Value** parser state<br>**Depth - 1**|
|Key        |First matched token (that is not `}`)|
|Value      |Second matched token (that is not `}`)<br>**Start new property**|
|Open Brace |**Value** token equals `{`<br>**Depth + 1**|


<!--
## Points of Failure

There are a few issues that can occur with either malformed CFG syntax, or valid CFG syntax that LEGO Rock Raiders isn't prepared for.

### Double-slash Line Comments (`//`)

These are **not** valid comments
-->