## Things XPath can do: 
XPath: not just for walking trees, and not just in oXygen. 
Open <http://newtfire.org:8338/exist/apps/eXide/index.html> . Click “New XQuery”, and erase all content in the editing window. You’ll type (or paste) your XPath in the editing window and run it with the “Eval” button.
Try: 
```
current-dateTime()
```
Put a comma to separate so you can add some XPaths: 
```
current-dateTime(), 
current-date(),
```
and here's an arrow-operator to send the results of one function to a new function:
```
current-dateTime(), 
current-date(),
current-dateTime() => format-dateTime('[h].[m01][Pn] on [FNn], [D1o] [MNn]'),
```

These are "library functions" in XPath (and lots of programming languages have functions like these to do basic tasks.)
You can also type things like `2 + 2` (try it). 
Arithmetic operations: 

`4 div 2`, `5 mod 2`

### Sequences and Position: 
All XPath expressions return a **sequence**. Sequences may contain **XML nodes** (elements, attributes, etc.), **atomic values** (strings, numbers, etc.), or both. A sequence of one item is nonetheless a sequence, as is an empty sequence. Nested sequences are automatically flattened. So here are some atomic values, expressed in different ways to make a sequence of one, or a sequence of multiples. Plug these in and take a look at the results (what's the difference)?
```
"eat breakfast, write code, go to class",
"eat breakfast", "write code", "go to class",
("eat breakfast", "write code",  "go to class"),
```
You can "pull" data from a sequence based on its position: 
```
("eat breakfast", "write code", "go to class")[last()],
("eat breakfast", "write code", "go to class")[1],
("eat breakfast", "write code",  ("go to class", "eat lunch")[position() = 1])[last()]
```

### Working with XML trees: 
Switch to oXygen. Open URL: <http://digitalmitford.org/si.xml>


Resource: DHSI XPath class materials: https://ebeshero.github.io/UpTransformation/schedule.html 


