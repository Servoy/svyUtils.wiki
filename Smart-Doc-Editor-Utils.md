[TOC]

### Overview

Servoy now ships the **[Smart Doc Editor](https://github.com/Servoy/smartDocumentEditor/wiki)** component for rich in-app document editing. To compliment this component, we introduced the `svyUtils$documentEditor` module as part of the `SvyUtils` offering. This module provides additional utilities to manage **document merge** and **export** capabilities


### Getting Started

Install the [Smart Doc Editor](https://github.com/Servoy/smartDocumentEditor/wiki)  via the Servoy Package Manager (SPM), if you have not already.
`Help > Download Install with SPM`  This is a required dependency.

Then install the `svyUtils$documentEditor` module, also via the SPM. (Choose the *"Modules"* tab.) The module should be added as a dependency to your project, and the API will be available to you. You're ready to begin coding.


### Custom Tag Libraries

This module provides methods to embed custom data-bound tag libraries in the component with a simple API. The tags allow end users do design custom documents which can easily be [merged with data](#document-merge). This gives the best experience for end-users, who won't need to understand anything about your database or your code.

#### Basic Example

```javascript
function createTags() { 
	
	// create editor object (stored as form variable)
	editor = scopes.svyDocEditor.getInstance(elements.editor);
	
	// setup tag library
	editor.tagBuilder(datasources.db.example_data.orders)
		.addField('orderid')
		.addField('shipcity')
		.addField('orders_to_order_details.quantity')
		.build()
}
```

As you can see, a **DocumentEditor** object was created and bound to the runtime component. Then a **TagBuilder** object was then requested and bound to a specific data source `datasources.db.example_data.orders`. The tag builder can then generate field tags, using the **addField** method. Each field can be a primary or related data provider in the context of the tag builder's data source.  

The result could look something like this:
<img align="center" src="images/TagLibs.JPG" alt="Basic Example" width="33%" height="33%" />














#### Customize Tag Display Value





*For more info on tag libs and how to set tags at design-time, please see the [Smart Doc Editor](https://github.com/Servoy/smartDocumentEditor/wiki) wiki topic on **mention feeds***.

### Document Merge

A document editor component can be initialized to have custom tag libraries embedded in it. Each tag contains a **display value** (what the user will see) and a real value (what the application will see). When the document is merged, the tags will be replaced with real data. 

### PDF Export

### API Reference