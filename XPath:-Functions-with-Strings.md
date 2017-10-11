## Arguments in functions: what's an "argument"? 

We expect XPath functions to look like this: **functionName()**, but we're aware that they can sit in different places in an XPath expression depending on what you're trying to find out, and whether or not the function is expected to process **multiple** nodes (walking the XML tree and lots of nodes and calculating a `count()` or `distinct-values()` for example).  Some functions, like `name()` and `normalize-space()` are **only allowed to process one node at a time** and so we append them at the end of an XPath, with nothing inside. These functions are written in different ways for different purposes! 

The "things" that an XPath function is designed to process are called **arguments**, and some functions take just one. The `distinct-values()` function just takes a single argument, which is an XPath expression that walks the tree and collects all the nodes you designate: `distinct-values(//body//persName)` has one argument, and the argument portion is `//body//persName`. The `name()` and `normalize-space()` that have to land on each node and process it independently--those effectively take a single argument, too, and that argument is the individual node you've landed on to process. 

The functions we're introducing today take MULTIPLE arguments, so this will help call your attention to special syntax required for processing. When you look up a new XPath function to use, you want to pay attention to how many arguments it takes and what order those arguments are expected to have.

