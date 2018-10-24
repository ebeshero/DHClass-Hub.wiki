## Introducing XSLT (e**X**tensible **S**tylesheet **L**anguage for **T**ransformations)

We're introducing XSLT in oXygen with a simple Identity Transformation stylesheet, in which we make a few changes to an XML file. Later we'll be applying XSLT to change XML into other kinds of documents, including HTML for display on the web.

### Setting up oXygen to work on XSLT: A Housekeeping Checklist:
Have you done the following?
* FIRST TIME in oXygen: Shut off outputting "default attribute values" : 
    * Go to Options -> Preferences -> XML -> XSLT-FO-XQuery (turn triangle) -> Saxon -> Saxon HE/PE/EE and make sure to DESELECT "Expand attribute defaults ("-expand").  (Leaving this selected makes some cluttered output.) Click the "Apply" and "OK" buttons at the bottom of the screen to apply the change.

* Find and click on the tiny XSLT debugger button at top right of oXygen. The view changes to give you panels, for input (on left), XSLT processing (in middle), and output on right. (You might not see the output panel yet until you've run your first XSLT transformation.) 
    * Notice the "Select XML Source", the "XSL:" and "Output:" areas. You need the input and XSLT files you are processing to be selected here. If you have multiple XML and XSLT files open, the one visible is NOT necessarily the one you're running. What's running must always be selected in the boxes here.
    * Underneath "Select XML Source", choose Saxon-PE (you could use Saxon-HE, Saxon-PE, or Saxon-EE for our work). These are the most up-to-date Saxon parsers, and we need them. 

* Open a new XSLT file (and adapt it as we direct in the first assignment). Namespaces matter here: 
    * We have an XSLT namespace, an xpath-default-namespace (for when our source XML has a namespace (like the TEI), and a namespace for the output if you need it. 
    * On the XSLT stylesheet, set the version number to 3.0 (we're using the latest features for this Identity transformation).   
    * Open our Georg Forster XML file (linked from XSLT Ex 1. This is our source file that we'll be changing.

   




