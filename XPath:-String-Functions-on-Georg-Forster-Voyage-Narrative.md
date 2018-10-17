A volunteer will test and insert XPath expressions here that we go over in class:

In the Georg Forster file, let's find/do the following:

**`contains(., ' ')`**: (literal text searches only) 
Find all the date elements that contain a literal square bracket character: `[`
```

```

**`matches(., ' ')`**: (regex patterns, which may also include literal text)
Find all the date elements that contain 4 digits together (like a 4-digit year)
```

```
Find all the persName elements that start with a lower-case letter (note how caret and dollar-sign work in XML nodes):
```

```


For more detailed discussion of XPath string functions, see https://github.com/ebeshero/DHClass-Hub/wiki/XPath:-Functions-with-Strings
