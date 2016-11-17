## Installation
TBD

## How To Use

### XPath in statusbar
When working in documents containing XML markup, the XPath of the element or attribute at the caret position is tracked in the statusbar.

![Displays the XPath of the element or attribute at the caret position in the statusbar.](https://github.com/uli-weltersbach/XPathInformation/blob/master/ReasonCodeExample.XPathInformation/Assets/Screenshots/Statusbar.png)

### Copying an XPath to the clipboard
When an element or attribute is selected in the Visual Studio editor, the corresponding XPath can be copied to the clipboard in various formats, described in the following.

#### Generic
Copy an XPath which matches the current element or attribute and all similar elements or attributes in the document, including the correct XML namespaces.

![Copying the generic XPath to an element or attribute.](https://github.com/uli-weltersbach/XPathInformation/blob/master/ReasonCodeExample.XPathInformation/Assets/Screenshots/Copy-generic-XPath.png)

#### Simple

* Copy the XPath of elements and attributes in various formats (incl. XMLNS, excl. XMLNS, absolute path etc.).
* Run XPath queries via tool window.
* Click search results to navigate.
* Configure various options to match your XPath needs (e.g. XMLNS abbreviations to use when copying XPaths).