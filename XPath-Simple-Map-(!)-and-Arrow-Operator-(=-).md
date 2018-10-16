## Simple Map `!`
Takes the results of a multiple sequence and maps them one-to-one to the results of a function that accepts multiple sequence input. 
Example: `//* ! name(.)`
This is yields the same results as setting the name() function at the end of the XPath expression: 
`//*/name()`
You can use simple map whenever you're applying a function that works in a one-to-one (or one-by-one) relationship over your sequence.

## Arrow Operator (or collator): `=>`
Takes the results of any XPath sequence and hands them to a function that produces a single calculation (Think: e pluribus unum => from the many, one.) This can be used when you want to retrieve a count of the number of nodes you're retrieving, or a sum of a series of numerical values. You can also use it to calculate the distinct-values() of a sequence. 
Using the arrow operator *collates* the results of a sequence. This is the same as taking a function and wrapping it around an XPath expression. 

Examples:
 `//placeName => distinct-values()`  same as `distinct-values(//placeName)`

`//placeName => distinct-values() => count()` same as `count(distinct-values(//placeName))`

Simple map and the arrow operator were introduced to increase the legibility of complex XPath expressions. 


