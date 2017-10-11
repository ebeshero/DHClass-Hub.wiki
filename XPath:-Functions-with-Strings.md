## Arguments in functions: what's an argument in XPath? 

We expect XPath functions to look like this: **functionName()**, but we're aware that they can sit in different places in an XPath expression depending on what you're trying to find out, and whether or not the function is expected to process **multiple** nodes (walking the XML tree and lots of nodes and calculating a `count()` or `distinct-values()` for example).  Some functions, like `name()` and `normalize-space()` are **only allowed to process one node at a time** and so we append them at the end of an XPath, with nothing inside. These functions are written in different ways for different purposes! 

The "things" that an XPath function is designed to process are called **arguments**, and some functions take just one. The `distinct-values()` function just takes a single argument, which is an XPath expression that walks the tree and collects all the nodes you designate: `distinct-values(//body//persName)` has one argument, and the argument portion is `//body//persName`. The `name()` and `normalize-space()` that have to land on each node and process it independently--those effectively take a single argument, too, and that argument is the individual node you've landed on to process. 

The functions we're introducing today take MULTIPLE arguments, so this will help call your attention to special syntax required for processing. When you look up a new XPath function to use, you want to pay attention to how many arguments it takes and what order those arguments are expected to have.

## String functions, and their multiple arguments:

We're introducing some functions that help you locate pieces of strings inside XML tree nodes. Rather than evaluate whether a whole node is `=` or `eq` to a string using a comparison operator, the XPath functions `contains()` and `matches()` can help you locate a portion or "snip" of something in your XML nodes. The functions contains() and matches() are like twins--they're structured just the same, only `matches()` lets you hunt for regular expression patterns, while `contains()` is limited to searching for literal strings. 

Both of these have to process one node at a time, and they take TWO arguments, which we think of as "haystack" and "needle" (because we use them when we are trying to "find a needle in a haystack"):

```
contains(XPath_node, "literal_string")
matches(XPath_node, "regexPattern")
```

The XPath node is your haystack, and the string is the "needle" you're hunting for. The arguments have to come in this order for XPath to understand first **where** it's looking and then **what** it's trying to find. 

With the Forster file open, let's take a look at some of the matches() expression. You can tell your friends that in DH class, we like to play with matches()! ;-) 

```
//p[matches(., '[0-9]')]   (We get 589 items, and notice that these match all they way deep down, into descendant elements!)

//p[matches(., '[0-9]$')]  (Now that we put a `$` at the end of the regex expression, we get 33 results here. Look at the results and let's talk about the regex `^` and `$` here and what they mean in the XPath context! When we were working with plain text files, these regex symbols referred to the start or end of a line of text, but here in XPath they more precisely refer to the start or end of an XML node.)
```
### Surgical Precision with the text() node:
Now let's look at what happens when we process an element node, vs. a text() child node:

```
//p/text()[matches(., '[0-9]')]
//div/text()[matches(., '[0-9]']

//div/text()[matches(., '[0-9]']/parent::*
```

### Making a big ball of strings: `string-join()` and `concat()`
