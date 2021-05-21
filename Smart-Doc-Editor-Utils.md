[TOC]

### Overview

Servoy now ships the **[Smart Doc Editor](https://github.com/Servoy/smartDocumentEditor/wiki)** component for rich in-app document editing. To compliment this component, we introduced the `svyUtils$documentEditor` module as part of the `SvyUtils` offering. This module provides additional utilities to manage **document merge** and **export** capabilities



------


### Getting Started

Install the [Smart Doc Editor](https://github.com/Servoy/smartDocumentEditor/wiki)  via the Servoy Package Manager (SPM), if you have not already.
`Help > Download Install with SPM`  This is a required dependency.

Then install the `svyUtils$documentEditor` module, also via the SPM. (Choose the *"Modules"* tab.) The module should be added as a dependency to your project, and the API will be available to you. You're ready to begin coding.



------


### Custom Tag Libraries

This module provides methods to embed custom data-bound tag libraries in the component with a simple API. The tags allow end users do design custom documents which can easily be [merged with data](#document-merge). This gives the best experience for end-users, who won't need to understand anything about your database or your code. 

*For more info on tag libs and how to set tags at design-time, please see the [Smart Doc Editor](https://github.com/Servoy/smartDocumentEditor/wiki) wiki topic on **mention feeds***.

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

As you can see, a [DocumentEditor](#documenteditor) object was created and bound to the runtime component. Then a [TagBuilder](#tagbuilder) object was then requested and bound to a specific data source `datasources.db.example_data.orders`. The tag builder can then generate field tags, using the [addField](#addfield) method. Each field can be a primary or related `DataProvider` in the context of the tag builder's data source.  

The list of available tags is shown in a type-ahead selector whenever the `#` key is pressed. The result could look something like this:

<img src="images/TagLibs.JPG" alt="Basic Example" width="50%" height="50%" />



#### Customize Tag Display Value

Each tag has a `displayValue`, which is what the user will see. 

By default, the [TagBuilder](#tagbuilder) will generate a default value based on the data provider. If it's a *real* column in the tag builder's data source, the [JSColumn.title](https://wiki.servoy.com/display/DOCS/JSColumn#JSColumn-getTitle()) property is used. If the title property is empty, or the data provider is derived (i.e. calculated or aggregated), then the builder will *prettify* the name, with capital casing and spaces. For example, `product_description` would become `Product Description`.

Custom display values can be specified with the [addField](#addfield) method as an optional parameter `displayValue`.  For example:

```javascript
editor.tagBuilder(datasources.db.example_data.orders)
		.addField('shipcity', 'Destination City')
		.build()
```

The result could look something like this:

<img src="images/svyDocEditorTagLibsDisplayValue.JPG" alt="Tag Display Value" width="33%" height="33%" />



#### Showing Related Data

The [TagBuilder](#tagbuilder) can generate data-bound tags for any path in your data model, as long as it is traversable from the data source. Simply add the full path of the related data provider as a `String`. For example:

```javascript
editor.tagBuilder(datasources.db.example_data.orders)
		.addField('orders_to_customers.companyname', 'Customer.Name')
```

The result could look something like this:



<img src="images/svyDocEditorTagLibsRelated.JPG" alt="Related Data" width="33%" height="33%" />



### Repeat Tags

Because tag libraries are data-bound, they can be used to generate repeating content. This happens automatically when a relation is specified in the [addField](#addfield) method. The TagBuilder assumed a related [FoundSet](https://wiki.servoy.com/display/DOCS/JSFoundSet) could have many records. Therefore any related data provider will generate a repeat tag. 





------

### Document Merge

A document editor component can be initialized to have custom tag libraries embedded in it. Each tag contains a **display value** (what the user will see) and a real value (what the application will see). When the document is merged, the tags will be replaced with real data. 

### PDF Export



------

### API Reference

#### DocumentEditor

#### TagBuilder

Methods

#### Exporter

|                  |          |
| ---------------- | -------- |
| this is **bold** | *FOOBAR* |

```javascript
function foo()
```

<img src="images/TagLibs.JPG" alt="text" style="zoom:33%;" />