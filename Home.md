## Installation
TBD

## How To Use

### XPath in statusbar
When working in documents containing XML markup, the XPath of the element or attribute at the caret position is tracked in the statusbar.

![Displays the XPath of the element or attribute at the caret position in the statusbar.](https://github.com/uli-weltersbach/XPathInformation/blob/master/ReasonCodeExample.XPathInformation/Assets/Screenshots/Statusbar.png)

### Copying an XPath to the clipboard
When an element or attribute is selected in the Visual Studio editor, the corresponding XPath can be copied to the clipboard in various formats, described in the following.

### Generic XPath
Copy an XPath which matches the current element or attribute and all similar elements or attributes in the document, including the correct XML namespaces.

__Returns one ore more results.__

![Copying the generic XPath to an element or attribute.](https://github.com/uli-weltersbach/XPathInformation/blob/master/ReasonCodeExample.XPathInformation/Assets/Screenshots/Copy-generic-XPath.png)

### Absolute XPath
Copy an XPath which matches the current element or attribute by index, including the correct XML namespaces. 

__Returns exactly one result.__

![Copying the absolute XPath to an element or attribute.](https://github.com/uli-weltersbach/XPathInformation/blob/master/ReasonCodeExample.XPathInformation/Assets/Screenshots/Copy-absolute-XPath.png)

#### Distinct XPath
In some cases you'd like to consistenly get only one result, but can't use an absolute XPath because the content which the XPath targets changes (e.g. new settings added to an App.config or Web.config file).

For these situations you can use an XPath which relies on some distinct feature of the element you're targeting, e.g. an attribute value: "name", "id" and "type" are common examples.
You can configure which attributes and/or elements to use when generating distinct XPaths via the options page of the extension.

__Returns exactly one result if configured appropriately.__

![Copying the distinct XPath to an element or attribute.](https://github.com/uli-weltersbach/XPathInformation/blob/master/ReasonCodeExample.XPathInformation/Assets/Screenshots/Copy-distinct-XPath.png)

![Configuring which traits to use when generating a distinct XPath to an element or attribute.](https://github.com/uli-weltersbach/XPathInformation/blob/master/ReasonCodeExample.XPathInformation/Assets/Screenshots/Distinct-XPath-options.png)

### Simple XPath

* Copy the XPath of elements and attributes in various formats (incl. XMLNS, excl. XMLNS, absolute path etc.).
* Run XPath queries via tool window.
* Click search results to navigate.
* Configure various options to match your XPath needs (e.g. XMLNS abbreviations to use when copying XPaths).