## Installation
### Visual Studio
Open Visual Studio, go to _Tools &rarr; Extensions and Updates... &rarr; Online_ and search for "XPath Information" or simply "xpath".

### Visual Studio Marketplace
Download the VSIX-file directly from the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=UliWeltersbach.XPathInformation).

## How To Use

### XPath in statusbar
When working in documents containing XML markup, the XPath of the element or attribute at the caret position is tracked in the statusbar.

![Displays the XPath of the element or attribute at the caret position in the statusbar.](https://github.com/uli-weltersbach/XPathInformation/blob/master/ReasonCodeExample.XPathInformation/Assets/Screenshots/Statusbar.png)

### Copy generic XPath

__E.g. `/packages/package/`. Returns one ore more results.__ 

Copy an XPath which matches the current element or attribute and all similar elements or attributes in the document, including the correct XML namespaces.

![Copying the generic XPath to an element or attribute.](https://github.com/uli-weltersbach/XPathInformation/blob/master/ReasonCodeExample.XPathInformation/Assets/Screenshots/Copy-generic-XPath.png)

### Copy absolute XPath

__E.g. `/packages[1]/package[5]`. Returns exactly one result.__

Copy an XPath which matches the current element or attribute by index, including the correct XML namespaces. 

![Copying the absolute XPath to an element or attribute.](https://github.com/uli-weltersbach/XPathInformation/blob/master/ReasonCodeExample.XPathInformation/Assets/Screenshots/Copy-absolute-XPath.png)

### Copy distinct XPath

__E.g. `/packages/package[@id='VSSDK.CoreUtility']`. Returns exactly one result if configured appropriately.__ 

In some cases you'd like to consistenly get only one result, but can't use an absolute XPath because the content which the XPath targets changes: e.g. an App.config or Web.config file which changes over time as settings are added and removed somewhere in the XML node tree.

For these situations you can use an XPath which relies on some distinct feature of the element you're targeting. I usually end up using attributes like "name", "id" or "type" which often contain unique values.

You can configure which attributes and/or elements to use when generating distinct XPaths via the options page of the extension.

![Copying the distinct XPath to an element or attribute.](https://github.com/uli-weltersbach/XPathInformation/blob/master/ReasonCodeExample.XPathInformation/Assets/Screenshots/Copy-distinct-XPath.png)

![Configuring which traits to use when generating a distinct XPath to an element or attribute.](https://github.com/uli-weltersbach/XPathInformation/blob/master/ReasonCodeExample.XPathInformation/Assets/Screenshots/Distinct-XPath-options.png)

### Copy XPath excl. XMLNS

__E.g. `/packages/package/element-in-custom-namespace`. Returns zero(!) or more results.__ 

Copy an XPath which matches the current element or attribute, __excluding any XML namespaces__.

This feature can be used to communicate an XPath to another human when the XMLNS information is irrelevant.

![Copying the XPath excl. XMLNS to an element or attribute.](https://github.com/uli-weltersbach/XPathInformation/blob/master/ReasonCodeExample.XPathInformation/Assets/Screenshots/Copy-simple-XPath.png)

* Run XPath queries via tool window.
* Click search results to navigate.
* Configure various options to match your XPath needs (e.g. XMLNS abbreviations to use when copying XPaths).