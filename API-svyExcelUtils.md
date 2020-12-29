## Classes

<dl>
<dt><a href="#DataSetExcelWorkbook">DataSetExcelWorkbook</a> ⇐ <code><a href="#new_ServoyExcelWorkbook_new">ServoyExcelWorkbook</a></code></dt>
<dd></dd>
<dt><a href="#ExcelWorkbook">ExcelWorkbook</a></dt>
<dd></dd>
<dt><a href="#FoundSetExcelWorkbook">FoundSetExcelWorkbook</a> ⇐ <code><a href="#new_ServoyExcelWorkbook_new">ServoyExcelWorkbook</a></code></dt>
<dd></dd>
</dl>

## Members

<dl>
<dt><a href="#copies">copies</a> : <code>Number</code></dt>
<dd><p>The number of copies</p>
</dd>
<dt><a href="#draft">draft</a> : <code>Boolean</code></dt>
<dd><p>Whether it is in draft mode</p>
</dd>
<dt><a href="#fitHeight">fitHeight</a> : <code>Number</code></dt>
<dd><p>The number of pages high to fit the sheet in</p>
</dd>
<dt><a href="#fitWidth">fitWidth</a> : <code>Number</code></dt>
<dd><p>The number of pages high to fit the sheet in</p>
</dd>
<dt><a href="#landscape">landscape</a> : <code>Boolean</code></dt>
<dd><p>Whether to print in landscape</p>
</dd>
<dt><a href="#mergedRegionType">mergedRegionType</a> : <code>Object</code></dt>
<dd></dd>
<dt><a href="#noColor">noColor</a> : <code>Boolean</code></dt>
<dd><p>Whether it is black and white</p>
</dd>
<dt><a href="#paperSize">paperSize</a> : <code>Number</code></dt>
<dd><p>The paper size</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#createPrintSetup">createPrintSetup()</a> ⇒ <code>PrintSetup</code></dt>
<dd><p>Creates a PrintSetup object that can be used in ExcelSheet.setPrintSetup() 
or to set the default print setup used when workbooks are created from
FoundSet or DataSet</p>
</dd>
<dt><a href="#createWorkbook">createWorkbook([templateOrFileType])</a> ⇒ <code><a href="#ExcelWorkbook">ExcelWorkbook</a></code></dt>
<dd><p>Returns an empty ExcelWorkbook</p>
</dd>
<dt><a href="#createWorkbookFromDataSet">createWorkbookFromDataSet(dataset, [columns], [headers], [templateOrFileType], [sheetNameToUse])</a> ⇒ <code><a href="#DataSetExcelWorkbook">DataSetExcelWorkbook</a></code></dt>
<dd><p>Creates an ExcelWorkbook from the given dataset<p></p>
<p>If a template is provided, the dataset will be inserted in the given sheet</p>
</dd>
<dt><a href="#createWorkbookFromFoundSet">createWorkbookFromFoundSet(foundset, dataproviders, [headers], [templateOrFileType], [sheetNameToUse])</a> ⇒ <code><a href="#FoundSetExcelWorkbook">FoundSetExcelWorkbook</a></code></dt>
<dd><p>Creates an ExcelWorkbook from the given foundset<p></p>
<p>If a templateOrFileType is provided, the foundset will be inserted in the given sheet</p>
</dd>
<dt><a href="#getCellReferenceFromRange">getCellReferenceFromRange(firstRow, lastRow, firstColumn, lastColumn)</a> ⇒ <code>String</code></dt>
<dd><p>Creates a cell reference (e.g. &quot;A4:C92&quot;) from the given range</p>
</dd>
<dt><a href="#getRangeFromCellReference">getRangeFromCellReference(cellReference)</a> ⇒ <code>Object</code></dt>
<dd><p>Converts a cell reference (e.g. &quot;B4:AK234&quot; or &quot;C6&quot;) to an object holding first and last row and column</p>
</dd>
<dt><a href="#getWorkbook">getWorkbook(original)</a> ⇒ <code><a href="#ExcelWorkbook">ExcelWorkbook</a></code></dt>
<dd><p>Returns an ExcelWorkbook from the given file or media URL</p>
</dd>
<dt><a href="#isLoaded">isLoaded()</a> ⇒ <code>Boolean</code></dt>
<dd><p>If true, all required libraries are present and the scope can be used</p>
</dd>
<dt><a href="#set">set()</a></dt>
<dd></dd>
<dt><a href="#setDefaultPrintSetup">setDefaultPrintSetup(setup)</a></dt>
<dd><p>Sets the default print setup used when workbooks are created from FoundSet or DataSet</p>
</dd>
</dl>

<a name="DataSetExcelWorkbook"></a>

## DataSetExcelWorkbook ⇐ [<code>ServoyExcelWorkbook</code>](#new_ServoyExcelWorkbook_new)
**Extends**: [<code>ServoyExcelWorkbook</code>](#new_ServoyExcelWorkbook_new)  


* [DataSetExcelWorkbook](#DataSetExcelWorkbook) ⇐ [<code>ServoyExcelWorkbook</code>](#new_ServoyExcelWorkbook_new)
    * _inner_
        * [~dataFilled](#DataSetExcelWorkbook..dataFilled) : <code>Boolean</code>
    * _instance_
        * [.cloneCellStyle(cellStyle)](#ExcelWorkbook+cloneCellStyle) ⇒ [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
        * [.cloneFont(font)](#ExcelWorkbook+cloneFont) ⇒ [<code>ExcelFont</code>](#new_ExcelFont_new)
        * [.cloneSheet(indexToClone)](#ExcelWorkbook+cloneSheet) ⇒ [<code>ExcelSheet</code>](#new_ExcelSheet_new)
        * [.close()](#ExcelWorkbook+close)
        * [.createCellStyle()](#ExcelWorkbook+createCellStyle) ⇒ [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
        * [.createColumnStyle(columnIndex)](#ServoyExcelWorkbook+createColumnStyle) ⇒ [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
        * [.createFont()](#ExcelWorkbook+createFont) ⇒ [<code>ExcelFont</code>](#new_ExcelFont_new)
        * [.createHeaderStyle()](#ServoyExcelWorkbook+createHeaderStyle) ⇒ [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
        * [.createRowStyle()](#ServoyExcelWorkbook+createRowStyle) ⇒ [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
        * [.createSheet(sheetName)](#ExcelWorkbook+createSheet) ⇒ [<code>ExcelSheet</code>](#new_ExcelSheet_new)
        * [.fillData()](#DataSetExcelWorkbook+fillData)
        * [.getBytes()](#ServoyExcelWorkbook+getBytes) ⇒ <code>[ &#x27;Array&#x27; ].&lt;byte&gt;</code>
        * [.getDataSet()](#DataSetExcelWorkbook+getDataSet) ⇒ <code>JSDataSet</code>
        * [.getNumberOfSheets()](#ExcelWorkbook+getNumberOfSheets) ⇒ <code>Number</code>
        * [.getSheet(sheetName)](#ExcelWorkbook+getSheet) ⇒ [<code>ExcelSheet</code>](#new_ExcelSheet_new)
        * [.getSheetAt(index)](#ExcelWorkbook+getSheetAt) ⇒ [<code>ExcelSheet</code>](#new_ExcelSheet_new)
        * [.getSheetNameAt(index)](#ExcelWorkbook+getSheetNameAt) ⇒ <code>String</code>
        * [.getSheetNames()](#ExcelWorkbook+getSheetNames) ⇒ <code>[ &#x27;Array&#x27; ].&lt;String&gt;</code>
        * [.removeSheetAt(index)](#ExcelWorkbook+removeSheetAt)
        * [.setFormatForColumn(columnIndex, format)](#ServoyExcelWorkbook+setFormatForColumn)
        * [.setSheetNameAt(index, name)](#ExcelWorkbook+setSheetNameAt)
        * [.writeToFile(targetFile)](#ServoyExcelWorkbook+writeToFile) ⇒ <code>Boolean</code>
        * [.autoSizeColumns](#ServoyExcelWorkbook+autoSizeColumns) : <code>Boolean</code>
        * [.columnFormats](#ServoyExcelWorkbook+columnFormats) : <code>[ &#x27;Array&#x27; ].&lt;String&gt;</code>
        * [.columnStyles](#ServoyExcelWorkbook+columnStyles) : [<code>[ &#x27;Array&#x27; ].&lt;ExcelCellStyle&gt;</code>](#new_ExcelCellStyle_new)
        * [.dataset](#DataSetExcelWorkbook+dataset) : <code>JSDataSet</code>
        * [.defaultDateFormat](#ServoyExcelWorkbook+defaultDateFormat) : <code>String</code>
        * [.defaultNumberFormat](#ServoyExcelWorkbook+defaultNumberFormat) : <code>String</code>
        * [.freezeFirstRow](#ServoyExcelWorkbook+freezeFirstRow) : <code>Boolean</code>
        * [.headerStyle](#ServoyExcelWorkbook+headerStyle) : [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
        * [.rowStyle](#ServoyExcelWorkbook+rowStyle) : [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
        * [.setAutoFilter](#ServoyExcelWorkbook+setAutoFilter) : <code>Boolean</code>
        * [.sheet](#ServoyExcelWorkbook+sheet) : [<code>ExcelSheet</code>](#new_ExcelSheet_new)
        * [.sheetName](#ServoyExcelWorkbook+sheetName) : <code>String</code>
        * [.startColumn](#ServoyExcelWorkbook+startColumn) : <code>Number</code>
        * [.startRow](#ServoyExcelWorkbook+startRow) : <code>Number</code>
        * [.wb](#ExcelWorkbook+wb) : <code>Packages.org.apache.poi.ss.usermodel.Workbook</code>
        * [.workbook](#ServoyExcelWorkbook+workbook) : [<code>ExcelWorkbook</code>](#ExcelWorkbook)
    * [new DataSetExcelWorkbook(dataset, [columns], [headers], [templateOrFileType], [sheetNameToUse])](#new_DataSetExcelWorkbook_new)


* * *

<a name="DataSetExcelWorkbook..dataFilled"></a>

### DataSetExcelWorkbook~dataFilled : <code>Boolean</code>


* * *

<a name="ExcelWorkbook+cloneCellStyle"></a>

### dataSetExcelWorkbook.cloneCellStyle(cellStyle) ⇒ [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
Clones the given ExcelCellStyle



| Param | Type |
| --- | --- |
| cellStyle | [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new) | 


* * *

<a name="ExcelWorkbook+cloneFont"></a>

### dataSetExcelWorkbook.cloneFont(font) ⇒ [<code>ExcelFont</code>](#new_ExcelFont_new)
Clones the given font and returns a new ExcelFont



| Param | Type |
| --- | --- |
| font | [<code>ExcelFont</code>](#new_ExcelFont_new) | 


* * *

<a name="ExcelWorkbook+cloneSheet"></a>

### dataSetExcelWorkbook.cloneSheet(indexToClone) ⇒ [<code>ExcelSheet</code>](#new_ExcelSheet_new)
Creates an ExcelSheet from an existing sheet in the Workbook

**Returns**: [<code>ExcelSheet</code>](#new_ExcelSheet_new) - clone  


| Param | Type | Description |
| --- | --- | --- |
| indexToClone | <code>Number</code> | one based |


* * *

<a name="ExcelWorkbook+close"></a>

### dataSetExcelWorkbook.close()
Closes this workbook



* * *

<a name="ExcelWorkbook+createCellStyle"></a>

### dataSetExcelWorkbook.createCellStyle() ⇒ [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
Creates an empty ExcelCellStyle



* * *

<a name="ServoyExcelWorkbook+createColumnStyle"></a>

### dataSetExcelWorkbook.createColumnStyle(columnIndex) ⇒ [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
Creates and returns an ExcelCellStyle used for a specific column



| Param | Type |
| --- | --- |
| columnIndex | <code>Number</code> | 


* * *

<a name="ExcelWorkbook+createFont"></a>

### dataSetExcelWorkbook.createFont() ⇒ [<code>ExcelFont</code>](#new_ExcelFont_new)
Creates a font



* * *

<a name="ServoyExcelWorkbook+createHeaderStyle"></a>

### dataSetExcelWorkbook.createHeaderStyle() ⇒ [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
Creates and returns an ExcelCellStyle used for the header row



* * *

<a name="ServoyExcelWorkbook+createRowStyle"></a>

### dataSetExcelWorkbook.createRowStyle() ⇒ [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
Creates and returns an ExcelCellStyle used for a data row



* * *

<a name="ExcelWorkbook+createSheet"></a>

### dataSetExcelWorkbook.createSheet(sheetName) ⇒ [<code>ExcelSheet</code>](#new_ExcelSheet_new)
Creates a sheet with the given name<p>
This method makes sure that no illegal names are provided and might change the name if needed



| Param | Type |
| --- | --- |
| sheetName | <code>String</code> | 


* * *

<a name="DataSetExcelWorkbook+fillData"></a>

### dataSetExcelWorkbook.fillData()
Fills the sheet with the data of the foundset<p>
This is automatically done when <code>writeToFile()</code> or <code>getBytes()</code> is called

**Overrides**: [<code>fillData</code>](#ServoyExcelWorkbook+fillData)  


* * *

<a name="ServoyExcelWorkbook+getBytes"></a>

### dataSetExcelWorkbook.getBytes() ⇒ <code>[ &#x27;Array&#x27; ].&lt;byte&gt;</code>
Returns the data of this workbook as a byte[]

**Returns**: <code>[ &#x27;Array&#x27; ].&lt;byte&gt;</code> - bytes  


* * *

<a name="DataSetExcelWorkbook+getDataSet"></a>

### dataSetExcelWorkbook.getDataSet() ⇒ <code>JSDataSet</code>
Returns the dataset used to create this workbook



* * *

<a name="ExcelWorkbook+getNumberOfSheets"></a>

### dataSetExcelWorkbook.getNumberOfSheets() ⇒ <code>Number</code>
Returns the number of spreadsheets in the workbook



* * *

<a name="ExcelWorkbook+getSheet"></a>

### dataSetExcelWorkbook.getSheet(sheetName) ⇒ [<code>ExcelSheet</code>](#new_ExcelSheet_new)
Returns the sheet with the given name (case insensitive match)



| Param | Type |
| --- | --- |
| sheetName | <code>String</code> | 


* * *

<a name="ExcelWorkbook+getSheetAt"></a>

### dataSetExcelWorkbook.getSheetAt(index) ⇒ [<code>ExcelSheet</code>](#new_ExcelSheet_new)
Returns the ExcelSheet object at the given index



| Param | Type |
| --- | --- |
| index | <code>Number</code> | 


* * *

<a name="ExcelWorkbook+getSheetNameAt"></a>

### dataSetExcelWorkbook.getSheetNameAt(index) ⇒ <code>String</code>
Returns the name of the sheet at the given index

**Returns**: <code>String</code> - sheetName  


| Param | Type |
| --- | --- |
| index | <code>Number</code> | 


* * *

<a name="ExcelWorkbook+getSheetNames"></a>

### dataSetExcelWorkbook.getSheetNames() ⇒ <code>[ &#x27;Array&#x27; ].&lt;String&gt;</code>
Returns all sheet names



* * *

<a name="ExcelWorkbook+removeSheetAt"></a>

### dataSetExcelWorkbook.removeSheetAt(index)
Removes the sheet at the given index



| Param | Type |
| --- | --- |
| index | <code>Number</code> | 


* * *

<a name="ServoyExcelWorkbook+setFormatForColumn"></a>

### dataSetExcelWorkbook.setFormatForColumn(columnIndex, format)
Sets a date or number format used for the given column



| Param | Type |
| --- | --- |
| columnIndex | <code>Number</code> | 
| format | <code>String</code> | 


* * *

<a name="ExcelWorkbook+setSheetNameAt"></a>

### dataSetExcelWorkbook.setSheetNameAt(index, name)
Sets the sheet name



| Param | Type |
| --- | --- |
| index | <code>Number</code> | 
| name | <code>String</code> | 


* * *

<a name="ServoyExcelWorkbook+writeToFile"></a>

### dataSetExcelWorkbook.writeToFile(targetFile) ⇒ <code>Boolean</code>
Writes this workbook to the given file

**Returns**: <code>Boolean</code> - success  


| Param | Type |
| --- | --- |
| targetFile | <code>String</code> \| <code>plugins.file.JSFile</code> | 


* * *

<a name="ServoyExcelWorkbook+autoSizeColumns"></a>

### dataSetExcelWorkbook.autoSizeColumns : <code>Boolean</code>
Whether or not all data columns should be auto sized



* * *

<a name="ServoyExcelWorkbook+columnFormats"></a>

### dataSetExcelWorkbook.columnFormats : <code>[ &#x27;Array&#x27; ].&lt;String&gt;</code>


* * *

<a name="ServoyExcelWorkbook+columnStyles"></a>

### dataSetExcelWorkbook.columnStyles : [<code>[ &#x27;Array&#x27; ].&lt;ExcelCellStyle&gt;</code>](#new_ExcelCellStyle_new)


* * *

<a name="DataSetExcelWorkbook+dataset"></a>

### dataSetExcelWorkbook.dataset : <code>JSDataSet</code>
The dataset used to create this workbook



* * *

<a name="ServoyExcelWorkbook+defaultDateFormat"></a>

### dataSetExcelWorkbook.defaultDateFormat : <code>String</code>
The default format used to format date values<p>
This can be overriden for specific columns by calling <code>setFormatForColumn()</code>



* * *

<a name="ServoyExcelWorkbook+defaultNumberFormat"></a>

### dataSetExcelWorkbook.defaultNumberFormat : <code>String</code>
The default format used to format number values<p>
This can be overriden for specific columns by calling <code>setFormatForColumn()</code>



* * *

<a name="ServoyExcelWorkbook+freezeFirstRow"></a>

### dataSetExcelWorkbook.freezeFirstRow : <code>Boolean</code>
Whether the header row is frozen or not

**Overrides**: [<code>freezeFirstRow</code>](#ServoyExcelWorkbook+freezeFirstRow)  


* * *

<a name="ServoyExcelWorkbook+headerStyle"></a>

### dataSetExcelWorkbook.headerStyle : [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
The style used for the header of the data

**Overrides**: [<code>headerStyle</code>](#ServoyExcelWorkbook+headerStyle)  


* * *

<a name="ServoyExcelWorkbook+rowStyle"></a>

### dataSetExcelWorkbook.rowStyle : [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
The style used for a data cell

**Overrides**: [<code>rowStyle</code>](#ServoyExcelWorkbook+rowStyle)  


* * *

<a name="ServoyExcelWorkbook+setAutoFilter"></a>

### dataSetExcelWorkbook.setAutoFilter : <code>Boolean</code>
Whether or not the data columns should be auto filtered or not

**Overrides**: [<code>setAutoFilter</code>](#ServoyExcelWorkbook+setAutoFilter)  


* * *

<a name="ServoyExcelWorkbook+sheet"></a>

### dataSetExcelWorkbook.sheet : [<code>ExcelSheet</code>](#new_ExcelSheet_new)
The ExcelSheet used or created



* * *

<a name="ServoyExcelWorkbook+sheetName"></a>

### dataSetExcelWorkbook.sheetName : <code>String</code>
The name of the sheet to be used<p>
When a template is used, data will be inserted in the<br>
sheet with this name or the first best if not found



* * *

<a name="ServoyExcelWorkbook+startColumn"></a>

### dataSetExcelWorkbook.startColumn : <code>Number</code>
The first column where data will be inserted (one based)



* * *

<a name="ServoyExcelWorkbook+startRow"></a>

### dataSetExcelWorkbook.startRow : <code>Number</code>
The first row where data will be inserted (one based)



* * *

<a name="ExcelWorkbook+wb"></a>

### dataSetExcelWorkbook.wb : <code>Packages.org.apache.poi.ss.usermodel.Workbook</code>
The internal workbook object



* * *

<a name="ServoyExcelWorkbook+workbook"></a>

### dataSetExcelWorkbook.workbook : [<code>ExcelWorkbook</code>](#ExcelWorkbook)
The ExcelWorkbook created



* * *

<a name="new_DataSetExcelWorkbook_new"></a>

### new DataSetExcelWorkbook(dataset, [columns], [headers], [templateOrFileType], [sheetNameToUse])
A DataSet based Excel workbook



| Param | Type | Description |
| --- | --- | --- |
| dataset | <code>JSDataSet</code> | the dataset |
| [columns] | <code>[ &#x27;Array&#x27; ].&lt;Number&gt;</code> | the column numbers to be included in the sheet |
| [headers] | <code>[ &#x27;Array&#x27; ].&lt;String&gt;</code> | the text to be used as column headers |
| [templateOrFileType] | <code>String</code> \| <code>plugins.file.JSFile</code> \| <code>Number</code> | either file or media URL pointing to an existing Excel to be used as template or one of the FILE_FORMAT constants when creating empty workbooks |
| [sheetNameToUse] | <code>String</code> | when a template is used, this is the name of the sheet to be filled |

**Example**  
```js
<pre>
var query = datasources.db.example_data.orders.createSelect();
query.result.add(query.columns.customerid);	
query.result.add(query.columns.shipname);
query.result.add(query.columns.shipaddress);
query.result.add(query.columns.shipcity);
query.result.add(query.columns.shipcountry);
query.result.add(query.columns.shippeddate);
query.result.add(query.columns.freight);	
var dataset = databaseManager.getDataSetByQuery(query, -1);

var wb = scopes.svyExcelUtils.createWorkbookFromDataSet(dataset, [2,3,4,5,6,7], ["Company", "Address", "City", "Country", "Order date", "Freight"]);

wb.setFormatForColumn(5, "yyyy-MM-dd");
wb.setFormatForColumn(6, "#,##0.00");
wb.sheetName = "Dataset export";
wb.autoSizeColumns = true;
wb.freezeFirstRow = true;
wb.setAutoFilter = true;

var headerStyle = wb.createHeaderStyle();
headerStyle.setFont("Calibri,1,12");
headerStyle.setFillForegroundColor(scopes.svyExcelUtils.INDEXED_COLOR.LIGHT_CORNFLOWER_BLUE);
headerStyle.setFillPattern(scopes.svyExcelUtils.FILL_PATTERN.SOLID_FOREGROUND);

wb.writeToFile("d:\\dataset.xls");
</pre>
```

* * *

<a name="ExcelWorkbook"></a>

## ExcelWorkbook

**Suppresswarnings(deprecated)**: needs to be added to prevent warnings from deprecated WorkbookFactory.create(Object)  

* [ExcelWorkbook](#ExcelWorkbook)
    * [.cloneCellStyle(cellStyle)](#ExcelWorkbook+cloneCellStyle) ⇒ [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
    * [.cloneFont(font)](#ExcelWorkbook+cloneFont) ⇒ [<code>ExcelFont</code>](#new_ExcelFont_new)
    * [.cloneSheet(indexToClone)](#ExcelWorkbook+cloneSheet) ⇒ [<code>ExcelSheet</code>](#new_ExcelSheet_new)
    * [.close()](#ExcelWorkbook+close)
    * [.createCellStyle()](#ExcelWorkbook+createCellStyle) ⇒ [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
    * [.createFont()](#ExcelWorkbook+createFont) ⇒ [<code>ExcelFont</code>](#new_ExcelFont_new)
    * [.createSheet(sheetName)](#ExcelWorkbook+createSheet) ⇒ [<code>ExcelSheet</code>](#new_ExcelSheet_new)
    * [.getBytes()](#ExcelWorkbook+getBytes) ⇒ <code>[ &#x27;Array&#x27; ].&lt;byte&gt;</code>
    * [.getNumberOfSheets()](#ExcelWorkbook+getNumberOfSheets) ⇒ <code>Number</code>
    * [.getSheet(sheetName)](#ExcelWorkbook+getSheet) ⇒ [<code>ExcelSheet</code>](#new_ExcelSheet_new)
    * [.getSheetAt(index)](#ExcelWorkbook+getSheetAt) ⇒ [<code>ExcelSheet</code>](#new_ExcelSheet_new)
    * [.getSheetNameAt(index)](#ExcelWorkbook+getSheetNameAt) ⇒ <code>String</code>
    * [.getSheetNames()](#ExcelWorkbook+getSheetNames) ⇒ <code>[ &#x27;Array&#x27; ].&lt;String&gt;</code>
    * [.removeSheetAt(index)](#ExcelWorkbook+removeSheetAt)
    * [.setSheetNameAt(index, name)](#ExcelWorkbook+setSheetNameAt)
    * [.writeToFile(targetFile)](#ExcelWorkbook+writeToFile) ⇒ <code>Boolean</code>
    * [.wb](#ExcelWorkbook+wb) : <code>Packages.org.apache.poi.ss.usermodel.Workbook</code>
    * [new ExcelWorkbook([templateOrFileType])](#new_ExcelWorkbook_new)


* * *

<a name="ExcelWorkbook+cloneCellStyle"></a>

### excelWorkbook.cloneCellStyle(cellStyle) ⇒ [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
Clones the given ExcelCellStyle



| Param | Type |
| --- | --- |
| cellStyle | [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new) | 


* * *

<a name="ExcelWorkbook+cloneFont"></a>

### excelWorkbook.cloneFont(font) ⇒ [<code>ExcelFont</code>](#new_ExcelFont_new)
Clones the given font and returns a new ExcelFont



| Param | Type |
| --- | --- |
| font | [<code>ExcelFont</code>](#new_ExcelFont_new) | 


* * *

<a name="ExcelWorkbook+cloneSheet"></a>

### excelWorkbook.cloneSheet(indexToClone) ⇒ [<code>ExcelSheet</code>](#new_ExcelSheet_new)
Creates an ExcelSheet from an existing sheet in the Workbook

**Returns**: [<code>ExcelSheet</code>](#new_ExcelSheet_new) - clone  


| Param | Type | Description |
| --- | --- | --- |
| indexToClone | <code>Number</code> | one based |


* * *

<a name="ExcelWorkbook+close"></a>

### excelWorkbook.close()
Closes this workbook



* * *

<a name="ExcelWorkbook+createCellStyle"></a>

### excelWorkbook.createCellStyle() ⇒ [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
Creates an empty ExcelCellStyle



* * *

<a name="ExcelWorkbook+createFont"></a>

### excelWorkbook.createFont() ⇒ [<code>ExcelFont</code>](#new_ExcelFont_new)
Creates a font



* * *

<a name="ExcelWorkbook+createSheet"></a>

### excelWorkbook.createSheet(sheetName) ⇒ [<code>ExcelSheet</code>](#new_ExcelSheet_new)
Creates a sheet with the given name<p>
This method makes sure that no illegal names are provided and might change the name if needed



| Param | Type |
| --- | --- |
| sheetName | <code>String</code> | 


* * *

<a name="ExcelWorkbook+getBytes"></a>

### excelWorkbook.getBytes() ⇒ <code>[ &#x27;Array&#x27; ].&lt;byte&gt;</code>
Returns this workbook as a byte[] array



* * *

<a name="ExcelWorkbook+getNumberOfSheets"></a>

### excelWorkbook.getNumberOfSheets() ⇒ <code>Number</code>
Returns the number of spreadsheets in the workbook



* * *

<a name="ExcelWorkbook+getSheet"></a>

### excelWorkbook.getSheet(sheetName) ⇒ [<code>ExcelSheet</code>](#new_ExcelSheet_new)
Returns the sheet with the given name (case insensitive match)



| Param | Type |
| --- | --- |
| sheetName | <code>String</code> | 


* * *

<a name="ExcelWorkbook+getSheetAt"></a>

### excelWorkbook.getSheetAt(index) ⇒ [<code>ExcelSheet</code>](#new_ExcelSheet_new)
Returns the ExcelSheet object at the given index



| Param | Type |
| --- | --- |
| index | <code>Number</code> | 


* * *

<a name="ExcelWorkbook+getSheetNameAt"></a>

### excelWorkbook.getSheetNameAt(index) ⇒ <code>String</code>
Returns the name of the sheet at the given index

**Returns**: <code>String</code> - sheetName  


| Param | Type |
| --- | --- |
| index | <code>Number</code> | 


* * *

<a name="ExcelWorkbook+getSheetNames"></a>

### excelWorkbook.getSheetNames() ⇒ <code>[ &#x27;Array&#x27; ].&lt;String&gt;</code>
Returns all sheet names



* * *

<a name="ExcelWorkbook+removeSheetAt"></a>

### excelWorkbook.removeSheetAt(index)
Removes the sheet at the given index



| Param | Type |
| --- | --- |
| index | <code>Number</code> | 


* * *

<a name="ExcelWorkbook+setSheetNameAt"></a>

### excelWorkbook.setSheetNameAt(index, name)
Sets the sheet name



| Param | Type |
| --- | --- |
| index | <code>Number</code> | 
| name | <code>String</code> | 


* * *

<a name="ExcelWorkbook+writeToFile"></a>

### excelWorkbook.writeToFile(targetFile) ⇒ <code>Boolean</code>
Writes this workbook to the given targetFile

**Returns**: <code>Boolean</code> - success  


| Param | Type |
| --- | --- |
| targetFile | <code>plugins.file.JSFile</code> \| <code>String</code> | 


* * *

<a name="ExcelWorkbook+wb"></a>

### excelWorkbook.wb : <code>Packages.org.apache.poi.ss.usermodel.Workbook</code>
The internal workbook object



* * *

<a name="new_ExcelWorkbook_new"></a>

### new ExcelWorkbook([templateOrFileType])
Creates an empty Excel workbook or reads the one provided



| Param | Type | Description |
| --- | --- | --- |
| [templateOrFileType] | <code>String</code> \| <code>plugins.file.JSFile</code> \| <code>Number</code> \| <code>Array.&lt;byte&gt;</code> | either a path, mediaUrl, JSFile or byte[] when reading an existing workbook or one of the FILE_FORMAT constants when creating empty workbooks |

**Example**  
```js
<pre>
// Create workbook and sheet
var workbook = new scopes.svyExcelUtils.Workbook(scopes.svyExcelUtils.FILE_FORMAT.XLSX);
var sheet = workbook.createSheet("Test");

// Create style for the header
var headerStyle = workbook.createCellStyle();
headerStyle
   .setFont("Arial,1,12")
   .setFillPattern(scopes.svyExcelUtils.FILL_PATTERN.SOLID_FOREGROUND)
   .setFillForegroundColor(scopes.svyExcelUtils.INDEXED_COLOR.LIGHT_ORANGE)
   .setAlignment(scopes.svyExcelUtils.ALIGNMENT.CENTER);

var rowNum = 1;

// Create header row and cells
var row = sheet.createRow(rowNum ++);
var cell = row.createCell(1);
cell.setCellValue("Test 1", headerStyle);

cell = row.createCell(2);
cell.setCellValue("Test 2", headerStyle);

// Create some data and write to the sheet
var data = [[10, 35], [15, 47], [9, 22], [10, 33]];
for (var i = 0; i < data.length; i++) {
   row = sheet.createRow(rowNum ++);
   row.createCell(1).setCellValue(data[i][0]);
   row.createCell(2).setCellValue(data[i][1]);
}

// Create a style for the sum
var sumStyle = workbook.createCellStyle();
// Clone the default font, so we won't be changing the default
var font = sumStyle.cloneFont();
font.underline = scopes.svyExcelUtils.FONT_UNDERLINE.DOUBLE_ACCOUNTING;
font.isBold = true;

// Create formula cells at the bottom
row = sheet.createRow(rowNum ++);
cell = row.createCell(1);
cell.setCellStyle(sumStyle);
cell.setCellFormula("SUM(" + scopes.svyExcelUtils.getCellReferenceFromRange(2, 1 + data.length, 1, 1) + ")");

cell = row.createCell(2);
cell.setCellStyle(sumStyle);
cell.setCellFormula("SUM(" + scopes.svyExcelUtils.getCellReferenceFromRange(2, 1 + data.length, 2, 2) + ")");

// Write to file
var success = workbook.writeToFile("d:\\test.xls");
</pre>
```

* * *

<a name="FoundSetExcelWorkbook"></a>

## FoundSetExcelWorkbook ⇐ [<code>ServoyExcelWorkbook</code>](#new_ServoyExcelWorkbook_new)
**Extends**: [<code>ServoyExcelWorkbook</code>](#new_ServoyExcelWorkbook_new)  


* [FoundSetExcelWorkbook](#FoundSetExcelWorkbook) ⇐ [<code>ServoyExcelWorkbook</code>](#new_ServoyExcelWorkbook_new)
    * _inner_
        * [~dataFilled](#FoundSetExcelWorkbook..dataFilled) : <code>Boolean</code>
    * _instance_
        * [.cloneCellStyle(cellStyle)](#ExcelWorkbook+cloneCellStyle) ⇒ [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
        * [.cloneFont(font)](#ExcelWorkbook+cloneFont) ⇒ [<code>ExcelFont</code>](#new_ExcelFont_new)
        * [.cloneSheet(indexToClone)](#ExcelWorkbook+cloneSheet) ⇒ [<code>ExcelSheet</code>](#new_ExcelSheet_new)
        * [.close()](#ExcelWorkbook+close)
        * [.createCellStyle()](#ExcelWorkbook+createCellStyle) ⇒ [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
        * [.createColumnStyle(columnIndex)](#ServoyExcelWorkbook+createColumnStyle) ⇒ [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
        * [.createFont()](#ExcelWorkbook+createFont) ⇒ [<code>ExcelFont</code>](#new_ExcelFont_new)
        * [.createHeaderStyle()](#ServoyExcelWorkbook+createHeaderStyle) ⇒ [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
        * [.createRowStyle()](#ServoyExcelWorkbook+createRowStyle) ⇒ [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
        * [.createSheet(sheetName)](#ExcelWorkbook+createSheet) ⇒ [<code>ExcelSheet</code>](#new_ExcelSheet_new)
        * [.fillData()](#FoundSetExcelWorkbook+fillData)
        * [.getBytes()](#ServoyExcelWorkbook+getBytes) ⇒ <code>[ &#x27;Array&#x27; ].&lt;byte&gt;</code>
        * [.getFoundSet()](#FoundSetExcelWorkbook+getFoundSet) ⇒ <code>JSFoundSet</code>
        * [.getNumberOfSheets()](#ExcelWorkbook+getNumberOfSheets) ⇒ <code>Number</code>
        * [.getSheet(sheetName)](#ExcelWorkbook+getSheet) ⇒ [<code>ExcelSheet</code>](#new_ExcelSheet_new)
        * [.getSheetAt(index)](#ExcelWorkbook+getSheetAt) ⇒ [<code>ExcelSheet</code>](#new_ExcelSheet_new)
        * [.getSheetNameAt(index)](#ExcelWorkbook+getSheetNameAt) ⇒ <code>String</code>
        * [.getSheetNames()](#ExcelWorkbook+getSheetNames) ⇒ <code>[ &#x27;Array&#x27; ].&lt;String&gt;</code>
        * [.removeSheetAt(index)](#ExcelWorkbook+removeSheetAt)
        * [.setFormatForColumn(columnIndex, format)](#ServoyExcelWorkbook+setFormatForColumn)
        * [.setSheetNameAt(index, name)](#ExcelWorkbook+setSheetNameAt)
        * [.writeToFile(targetFile)](#ServoyExcelWorkbook+writeToFile) ⇒ <code>Boolean</code>
        * [.autoSizeColumns](#ServoyExcelWorkbook+autoSizeColumns) : <code>Boolean</code>
        * [.columnFormats](#ServoyExcelWorkbook+columnFormats) : <code>[ &#x27;Array&#x27; ].&lt;String&gt;</code>
        * [.columnStyles](#ServoyExcelWorkbook+columnStyles) : [<code>[ &#x27;Array&#x27; ].&lt;ExcelCellStyle&gt;</code>](#new_ExcelCellStyle_new)
        * [.defaultDateFormat](#ServoyExcelWorkbook+defaultDateFormat) : <code>String</code>
        * [.defaultNumberFormat](#ServoyExcelWorkbook+defaultNumberFormat) : <code>String</code>
        * [.foundset](#FoundSetExcelWorkbook+foundset) : <code>JSFoundSet</code>
        * [.freezeFirstRow](#ServoyExcelWorkbook+freezeFirstRow) : <code>Boolean</code>
        * [.headerStyle](#ServoyExcelWorkbook+headerStyle) : [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
        * [.rowStyle](#ServoyExcelWorkbook+rowStyle) : [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
        * [.setAutoFilter](#ServoyExcelWorkbook+setAutoFilter) : <code>Boolean</code>
        * [.sheet](#ServoyExcelWorkbook+sheet) : [<code>ExcelSheet</code>](#new_ExcelSheet_new)
        * [.sheetName](#ServoyExcelWorkbook+sheetName) : <code>String</code>
        * [.startColumn](#ServoyExcelWorkbook+startColumn) : <code>Number</code>
        * [.startRow](#ServoyExcelWorkbook+startRow) : <code>Number</code>
        * [.wb](#ExcelWorkbook+wb) : <code>Packages.org.apache.poi.ss.usermodel.Workbook</code>
        * [.workbook](#ServoyExcelWorkbook+workbook) : [<code>ExcelWorkbook</code>](#ExcelWorkbook)
    * [new FoundSetExcelWorkbook(foundset, dataproviders, [headers], [templateOrFileType], [sheetNameToUse])](#new_FoundSetExcelWorkbook_new)


* * *

<a name="FoundSetExcelWorkbook..dataFilled"></a>

### FoundSetExcelWorkbook~dataFilled : <code>Boolean</code>


* * *

<a name="ExcelWorkbook+cloneCellStyle"></a>

### foundSetExcelWorkbook.cloneCellStyle(cellStyle) ⇒ [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
Clones the given ExcelCellStyle



| Param | Type |
| --- | --- |
| cellStyle | [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new) | 


* * *

<a name="ExcelWorkbook+cloneFont"></a>

### foundSetExcelWorkbook.cloneFont(font) ⇒ [<code>ExcelFont</code>](#new_ExcelFont_new)
Clones the given font and returns a new ExcelFont



| Param | Type |
| --- | --- |
| font | [<code>ExcelFont</code>](#new_ExcelFont_new) | 


* * *

<a name="ExcelWorkbook+cloneSheet"></a>

### foundSetExcelWorkbook.cloneSheet(indexToClone) ⇒ [<code>ExcelSheet</code>](#new_ExcelSheet_new)
Creates an ExcelSheet from an existing sheet in the Workbook

**Returns**: [<code>ExcelSheet</code>](#new_ExcelSheet_new) - clone  


| Param | Type | Description |
| --- | --- | --- |
| indexToClone | <code>Number</code> | one based |


* * *

<a name="ExcelWorkbook+close"></a>

### foundSetExcelWorkbook.close()
Closes this workbook



* * *

<a name="ExcelWorkbook+createCellStyle"></a>

### foundSetExcelWorkbook.createCellStyle() ⇒ [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
Creates an empty ExcelCellStyle



* * *

<a name="ServoyExcelWorkbook+createColumnStyle"></a>

### foundSetExcelWorkbook.createColumnStyle(columnIndex) ⇒ [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
Creates and returns an ExcelCellStyle used for a specific column



| Param | Type |
| --- | --- |
| columnIndex | <code>Number</code> | 


* * *

<a name="ExcelWorkbook+createFont"></a>

### foundSetExcelWorkbook.createFont() ⇒ [<code>ExcelFont</code>](#new_ExcelFont_new)
Creates a font



* * *

<a name="ServoyExcelWorkbook+createHeaderStyle"></a>

### foundSetExcelWorkbook.createHeaderStyle() ⇒ [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
Creates and returns an ExcelCellStyle used for the header row



* * *

<a name="ServoyExcelWorkbook+createRowStyle"></a>

### foundSetExcelWorkbook.createRowStyle() ⇒ [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
Creates and returns an ExcelCellStyle used for a data row



* * *

<a name="ExcelWorkbook+createSheet"></a>

### foundSetExcelWorkbook.createSheet(sheetName) ⇒ [<code>ExcelSheet</code>](#new_ExcelSheet_new)
Creates a sheet with the given name<p>
This method makes sure that no illegal names are provided and might change the name if needed



| Param | Type |
| --- | --- |
| sheetName | <code>String</code> | 


* * *

<a name="FoundSetExcelWorkbook+fillData"></a>

### foundSetExcelWorkbook.fillData()
Fills the sheet with the data of the foundset<p>
This is automatically done when <code>writeToFile()</code> or <code>getBytes()</code> is called

**Overrides**: [<code>fillData</code>](#ServoyExcelWorkbook+fillData)  


* * *

<a name="ServoyExcelWorkbook+getBytes"></a>

### foundSetExcelWorkbook.getBytes() ⇒ <code>[ &#x27;Array&#x27; ].&lt;byte&gt;</code>
Returns the data of this workbook as a byte[]

**Returns**: <code>[ &#x27;Array&#x27; ].&lt;byte&gt;</code> - bytes  


* * *

<a name="FoundSetExcelWorkbook+getFoundSet"></a>

### foundSetExcelWorkbook.getFoundSet() ⇒ <code>JSFoundSet</code>
Returns the foundset used to create this workbook



* * *

<a name="ExcelWorkbook+getNumberOfSheets"></a>

### foundSetExcelWorkbook.getNumberOfSheets() ⇒ <code>Number</code>
Returns the number of spreadsheets in the workbook



* * *

<a name="ExcelWorkbook+getSheet"></a>

### foundSetExcelWorkbook.getSheet(sheetName) ⇒ [<code>ExcelSheet</code>](#new_ExcelSheet_new)
Returns the sheet with the given name (case insensitive match)



| Param | Type |
| --- | --- |
| sheetName | <code>String</code> | 


* * *

<a name="ExcelWorkbook+getSheetAt"></a>

### foundSetExcelWorkbook.getSheetAt(index) ⇒ [<code>ExcelSheet</code>](#new_ExcelSheet_new)
Returns the ExcelSheet object at the given index



| Param | Type |
| --- | --- |
| index | <code>Number</code> | 


* * *

<a name="ExcelWorkbook+getSheetNameAt"></a>

### foundSetExcelWorkbook.getSheetNameAt(index) ⇒ <code>String</code>
Returns the name of the sheet at the given index

**Returns**: <code>String</code> - sheetName  


| Param | Type |
| --- | --- |
| index | <code>Number</code> | 


* * *

<a name="ExcelWorkbook+getSheetNames"></a>

### foundSetExcelWorkbook.getSheetNames() ⇒ <code>[ &#x27;Array&#x27; ].&lt;String&gt;</code>
Returns all sheet names



* * *

<a name="ExcelWorkbook+removeSheetAt"></a>

### foundSetExcelWorkbook.removeSheetAt(index)
Removes the sheet at the given index



| Param | Type |
| --- | --- |
| index | <code>Number</code> | 


* * *

<a name="ServoyExcelWorkbook+setFormatForColumn"></a>

### foundSetExcelWorkbook.setFormatForColumn(columnIndex, format)
Sets a date or number format used for the given column



| Param | Type |
| --- | --- |
| columnIndex | <code>Number</code> | 
| format | <code>String</code> | 


* * *

<a name="ExcelWorkbook+setSheetNameAt"></a>

### foundSetExcelWorkbook.setSheetNameAt(index, name)
Sets the sheet name



| Param | Type |
| --- | --- |
| index | <code>Number</code> | 
| name | <code>String</code> | 


* * *

<a name="ServoyExcelWorkbook+writeToFile"></a>

### foundSetExcelWorkbook.writeToFile(targetFile) ⇒ <code>Boolean</code>
Writes this workbook to the given file

**Returns**: <code>Boolean</code> - success  


| Param | Type |
| --- | --- |
| targetFile | <code>String</code> \| <code>plugins.file.JSFile</code> | 


* * *

<a name="ServoyExcelWorkbook+autoSizeColumns"></a>

### foundSetExcelWorkbook.autoSizeColumns : <code>Boolean</code>
Whether or not all data columns should be auto sized



* * *

<a name="ServoyExcelWorkbook+columnFormats"></a>

### foundSetExcelWorkbook.columnFormats : <code>[ &#x27;Array&#x27; ].&lt;String&gt;</code>


* * *

<a name="ServoyExcelWorkbook+columnStyles"></a>

### foundSetExcelWorkbook.columnStyles : [<code>[ &#x27;Array&#x27; ].&lt;ExcelCellStyle&gt;</code>](#new_ExcelCellStyle_new)


* * *

<a name="ServoyExcelWorkbook+defaultDateFormat"></a>

### foundSetExcelWorkbook.defaultDateFormat : <code>String</code>
The default format used to format date values<p>
This can be overriden for specific columns by calling <code>setFormatForColumn()</code>



* * *

<a name="ServoyExcelWorkbook+defaultNumberFormat"></a>

### foundSetExcelWorkbook.defaultNumberFormat : <code>String</code>
The default format used to format number values<p>
This can be overriden for specific columns by calling <code>setFormatForColumn()</code>



* * *

<a name="FoundSetExcelWorkbook+foundset"></a>

### foundSetExcelWorkbook.foundset : <code>JSFoundSet</code>
The foundset used to create this workbook



* * *

<a name="ServoyExcelWorkbook+freezeFirstRow"></a>

### foundSetExcelWorkbook.freezeFirstRow : <code>Boolean</code>
Whether the header row is frozen or not

**Overrides**: [<code>freezeFirstRow</code>](#ServoyExcelWorkbook+freezeFirstRow)  


* * *

<a name="ServoyExcelWorkbook+headerStyle"></a>

### foundSetExcelWorkbook.headerStyle : [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
The style used for the header of the data

**Overrides**: [<code>headerStyle</code>](#ServoyExcelWorkbook+headerStyle)  


* * *

<a name="ServoyExcelWorkbook+rowStyle"></a>

### foundSetExcelWorkbook.rowStyle : [<code>ExcelCellStyle</code>](#new_ExcelCellStyle_new)
The style used for a data cell

**Overrides**: [<code>rowStyle</code>](#ServoyExcelWorkbook+rowStyle)  


* * *

<a name="ServoyExcelWorkbook+setAutoFilter"></a>

### foundSetExcelWorkbook.setAutoFilter : <code>Boolean</code>
Whether or not the data columns should be auto filtered or not

**Overrides**: [<code>setAutoFilter</code>](#ServoyExcelWorkbook+setAutoFilter)  


* * *

<a name="ServoyExcelWorkbook+sheet"></a>

### foundSetExcelWorkbook.sheet : [<code>ExcelSheet</code>](#new_ExcelSheet_new)
The ExcelSheet used or created



* * *

<a name="ServoyExcelWorkbook+sheetName"></a>

### foundSetExcelWorkbook.sheetName : <code>String</code>
The name of the sheet to be used<p>
When a template is used, data will be inserted in the<br>
sheet with this name or the first best if not found



* * *

<a name="ServoyExcelWorkbook+startColumn"></a>

### foundSetExcelWorkbook.startColumn : <code>Number</code>
The first column where data will be inserted (one based)



* * *

<a name="ServoyExcelWorkbook+startRow"></a>

### foundSetExcelWorkbook.startRow : <code>Number</code>
The first row where data will be inserted (one based)



* * *

<a name="ExcelWorkbook+wb"></a>

### foundSetExcelWorkbook.wb : <code>Packages.org.apache.poi.ss.usermodel.Workbook</code>
The internal workbook object



* * *

<a name="ServoyExcelWorkbook+workbook"></a>

### foundSetExcelWorkbook.workbook : [<code>ExcelWorkbook</code>](#ExcelWorkbook)
The ExcelWorkbook created



* * *

<a name="new_FoundSetExcelWorkbook_new"></a>

### new FoundSetExcelWorkbook(foundset, dataproviders, [headers], [templateOrFileType], [sheetNameToUse])
A FoundSet based Excel workbook



| Param | Type | Description |
| --- | --- | --- |
| foundset | <code>JSFoundSet</code> | the foundset |
| dataproviders | <code>[ &#x27;Array&#x27; ].&lt;String&gt;</code> | the dataproviders to be used for the excel sheet |
| [headers] | <code>[ &#x27;Array&#x27; ].&lt;String&gt;</code> | the text to be used as column headers |
| [templateOrFileType] | <code>String</code> \| <code>plugins.file.JSFile</code> \| <code>Number</code> | either file or media URL pointing to an existing Excel to be used as template or one of the FILE_FORMAT constants when creating empty workbooks |
| [sheetNameToUse] | <code>String</code> | when a template is used, this is the name of the sheet to be filled |


* * *

<a name="ALIGNMENT"></a>

## ALIGNMENT : <code>enum</code>
Horizontal alignments used in ExcelCellStyle


**Properties**

| Name | Type | Default |
| --- | --- | --- |
| CENTER | <code>Packages.org.apache.poi.ss.usermodel.HorizontalAlignment</code> | <code>Packages.org.apache.poi.ss.usermodel.HorizontalAlignment.CENTER</code> | 
| CENTER_SELECTION | <code>Packages.org.apache.poi.ss.usermodel.HorizontalAlignment</code> | <code>Packages.org.apache.poi.ss.usermodel.HorizontalAlignment.CENTER_SELECTION</code> | 
| FILL | <code>Packages.org.apache.poi.ss.usermodel.HorizontalAlignment</code> | <code>Packages.org.apache.poi.ss.usermodel.HorizontalAlignment.FILL</code> | 
| GENERAL | <code>Packages.org.apache.poi.ss.usermodel.HorizontalAlignment</code> | <code>Packages.org.apache.poi.ss.usermodel.HorizontalAlignment.GENERAL</code> | 
| JUSTIFY | <code>Packages.org.apache.poi.ss.usermodel.HorizontalAlignment</code> | <code>Packages.org.apache.poi.ss.usermodel.HorizontalAlignment.JUSTIFY</code> | 
| LEFT | <code>Packages.org.apache.poi.ss.usermodel.HorizontalAlignment</code> | <code>Packages.org.apache.poi.ss.usermodel.HorizontalAlignment.LEFT</code> | 
| RIGHT | <code>Packages.org.apache.poi.ss.usermodel.HorizontalAlignment</code> | <code>Packages.org.apache.poi.ss.usermodel.HorizontalAlignment.RIGHT</code> | 
| DISTRIBUTED | <code>Packages.org.apache.poi.ss.usermodel.HorizontalAlignment</code> | <code>Packages.org.apache.poi.ss.usermodel.HorizontalAlignment.DISTRIBUTED</code> | 


* * *

<a name="BORDER"></a>

## BORDER : <code>enum</code>
Borders used in ExcelCellStyle


**Properties**

| Name | Type | Default |
| --- | --- | --- |
| DASH_DOT | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle</code> | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle.DASH_DOT</code> | 
| DASH_DOT_DOT | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle</code> | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle.DASH_DOT_DOT</code> | 
| DASHED | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle</code> | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle.DASHED</code> | 
| DOTTED | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle</code> | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle.DOTTED</code> | 
| DOUBLE | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle</code> | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle.DOUBLE</code> | 
| HAIR | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle</code> | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle.HAIR</code> | 
| MEDIUM | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle</code> | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle.MEDIUM</code> | 
| MEDIUM_DASH_DOT | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle</code> | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle.MEDIUM_DASH_DOT</code> | 
| MEDIUM_DASH_DOT_DOT | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle</code> | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle.MEDIUM_DASH_DOT_DOT</code> | 
| MEDIUM_DASHED | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle</code> | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle.MEDIUM_DASHED</code> | 
| NONE | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle</code> | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle.NONE</code> | 
| SLANTED_DASH_DOT | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle</code> | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle.SLANTED_DASH_DOT</code> | 
| THICK | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle</code> | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle.THICK</code> | 
| THIN | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle</code> | <code>Packages.org.apache.poi.ss.usermodel.BorderStyle.THIN</code> | 


* * *

<a name="CELL_TYPE"></a>

## CELL\_TYPE
Possible cell types


**Properties**

| Name | Default |
| --- | --- |
| BLANK | <code>Packages.org.apache.poi.ss.usermodel.CellType.BLANK</code> | 
| BOOLEAN | <code>Packages.org.apache.poi.ss.usermodel.CellType.BOOLEAN</code> | 
| ERROR | <code>Packages.org.apache.poi.ss.usermodel.CellType.ERROR</code> | 
| FORMULA | <code>Packages.org.apache.poi.ss.usermodel.CellType.FORMULA</code> | 
| NUMERIC | <code>Packages.org.apache.poi.ss.usermodel.CellType.NUMERIC</code> | 
| STRING | <code>Packages.org.apache.poi.ss.usermodel.CellType.STRING</code> | 


* * *

<a name="FILE_FORMAT"></a>

## FILE\_FORMAT
Possible file formats used instead of templates when creating empty workbooks


**Properties**

| Name | Default | Description |
| --- | --- | --- |
| XLS | <code>1</code> | XLS format |
| XLSX | <code>2</code> | XLSX format, requires additional libraries @see https://github.com/Servoy/svyUtils/wiki/ExcelUtils |
| SXLSX | <code>4</code> | Streaming version of the XLSX format to avoid out of memory errors |


* * *

<a name="FILL_PATTERN"></a>

## FILL\_PATTERN : <code>enum</code>
Fill patterns used in ExcelCellStyle


**Properties**

| Name | Type | Default |
| --- | --- | --- |
| NO_FILL | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType</code> | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType.NO_FILL</code> | 
| SOLID_FOREGROUND | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType</code> | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType.SOLID_FOREGROUND</code> | 
| FINE_DOTS | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType</code> | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType.FINE_DOTS</code> | 
| ALT_BARS | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType</code> | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType.ALT_BARS</code> | 
| SPARSE_DOTS | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType</code> | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType.SPARSE_DOTS</code> | 
| THICK_HORZ_BANDS | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType</code> | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType.THICK_HORZ_BANDS</code> | 
| THICK_VERT_BANDS | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType</code> | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType.THICK_VERT_BANDS</code> | 
| THICK_BACKWARD_DIAG | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType</code> | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType.THICK_BACKWARD_DIAG</code> | 
| THICK_FORWARD_DIAG | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType</code> | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType.THICK_FORWARD_DIAG</code> | 
| BIG_SPOTS | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType</code> | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType.BIG_SPOTS</code> | 
| BRICKS | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType</code> | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType.BRICKS</code> | 
| THIN_HORZ_BANDS | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType</code> | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType.THICK_HORZ_BANDS</code> | 
| THIN_VERT_BANDS | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType</code> | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType.THICK_VERT_BANDS</code> | 
| THIN_BACKWARD_DIAG | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType</code> | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType.THICK_FORWARD_DIAG</code> | 
| THIN_FORWARD_DIAG | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType</code> | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType.THICK_FORWARD_DIAG</code> | 
| SQUARES | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType</code> | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType.SQUARES</code> | 
| DIAMONDS | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType</code> | <code>Packages.org.apache.poi.ss.usermodel.FillPatternType.DIAMONDS</code> | 


* * *

<a name="FONT_UNDERLINE"></a>

## FONT\_UNDERLINE
Underline patterns used in ExcelFont


**Properties**

| Name | Default |
| --- | --- |
| DOUBLE | <code>Packages.org.apache.poi.hssf.usermodel.HSSFFont.U_DOUBLE</code> | 
| DOUBLE_ACCOUNTING | <code>Packages.org.apache.poi.hssf.usermodel.HSSFFont.U_DOUBLE_ACCOUNTING</code> | 
| NONE | <code>Packages.org.apache.poi.hssf.usermodel.HSSFFont.U_NONE</code> | 
| SINGLE | <code>Packages.org.apache.poi.hssf.usermodel.HSSFFont.U_SINGLE</code> | 
| SINGLE_ACCOUNTING | <code>Packages.org.apache.poi.hssf.usermodel.HSSFFont.U_SINGLE_ACCOUNTING</code> | 


* * *

<a name="INDEXED_COLOR"></a>

## INDEXED\_COLOR : <code>enum</code>
Colors from the Excel color palette


**Properties**

| Name | Type | Default |
| --- | --- | --- |
| AQUA | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.AQUA</code> | 
| BLACK | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.BLACK</code> | 
| BLUE | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.BLUE</code> | 
| BLUE_GREY | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.BLUE_GREY</code> | 
| BRIGHT_GREEN | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.BRIGHT_GREEN</code> | 
| BROWN | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.BROWN</code> | 
| CORAL | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.CORAL</code> | 
| CORNFLOWER_BLUE | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.CORNFLOWER_BLUE</code> | 
| DARK_BLUE | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.DARK_BLUE</code> | 
| DARK_GREEN | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.DARK_GREEN</code> | 
| DARK_RED | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.DARK_RED</code> | 
| DARK_TEAL | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.DARK_TEAL</code> | 
| DARK_YELLOW | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.DARK_YELLOW</code> | 
| GOLD | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.GOLD</code> | 
| GREEN | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.GREEN</code> | 
| GREY_25_PERCENT | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.GREY_25_PERCENT</code> | 
| GREY_40_PERCENT | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.GREY_40_PERCENT</code> | 
| GREY_50_PERCENT | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.GREY_50_PERCENT</code> | 
| GREY_80_PERCENT | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.GREY_80_PERCENT</code> | 
| INDIGO | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.INDIGO</code> | 
| LAVENDER | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.LAVENDER</code> | 
| LEMON_CHIFFON | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.LEMON_CHIFFON</code> | 
| LIGHT_BLUE | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.LIGHT_BLUE</code> | 
| LIGHT_CORNFLOWER_BLUE | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.LIGHT_CORNFLOWER_BLUE</code> | 
| LIGHT_GREEN | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.LIGHT_GREEN</code> | 
| LIGHT_ORANGE | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.LIGHT_ORANGE</code> | 
| LIGHT_TURQUOISE | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.LIGHT_TURQUOISE</code> | 
| LIGHT_YELLOW | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.LIGHT_YELLOW</code> | 
| LIME | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.LIME</code> | 
| MAROON | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.MAROON</code> | 
| OLIVE_GREEN | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.OLIVE_GREEN</code> | 
| ORANGE | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.ORANGE</code> | 
| ORCHID | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.ORCHID</code> | 
| PALE_BLUE | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.PALE_BLUE</code> | 
| PINK | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.PINK</code> | 
| PLUM | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.PLUM</code> | 
| RED | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.RED</code> | 
| ROSE | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.ROSE</code> | 
| ROYAL_BLUE | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.ROYAL_BLUE</code> | 
| SEA_GREEN | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.SEA_GREEN</code> | 
| SKY_BLUE | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.SKY_BLUE</code> | 
| TAN | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.TAN</code> | 
| TEAL | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.TEAL</code> | 
| TURQUOISE | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.TURQUOISE</code> | 
| VIOLET | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.VIOLET</code> | 
| WHITE | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.WHITE</code> | 
| YELLOW | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors</code> | <code>Packages.org.apache.poi.ss.usermodel.IndexedColors.YELLOW</code> | 


* * *

<a name="PAPER_SIZE"></a>

## PAPER\_SIZE
Possible paper sizes for a PrintSetup


**Properties**

| Name | Default |
| --- | --- |
| A3_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.A3_PAPERSIZE</code> | 
| A4_EXTRA_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.A4_EXTRA_PAPERSIZE</code> | 
| A4_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.A4_PAPERSIZE</code> | 
| A4_PLUS_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.A4_PLUS_PAPERSIZE</code> | 
| A4_ROTATED_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.A4_ROTATED_PAPERSIZE</code> | 
| A4_SMALL_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.A4_SMALL_PAPERSIZE</code> | 
| A4_TRANSVERSE_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.A4_TRANSVERSE_PAPERSIZE</code> | 
| A5_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.A5_PAPERSIZE</code> | 
| B4_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.B4_PAPERSIZE</code> | 
| B5_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.B5_PAPERSIZE</code> | 
| ELEVEN_BY_SEVENTEEN_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.ELEVEN_BY_SEVENTEEN_PAPERSIZE</code> | 
| ENVELOPE_10_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.ENVELOPE_10_PAPERSIZE</code> | 
| ENVELOPE_9_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.ENVELOPE_9_PAPERSIZE</code> | 
| ENVELOPE_C3_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.ENVELOPE_C3_PAPERSIZE</code> | 
| ENVELOPE_C4_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.ENVELOPE_C4_PAPERSIZE</code> | 
| ENVELOPE_C5_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.ENVELOPE_C5_PAPERSIZE</code> | 
| ENVELOPE_C6_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.ENVELOPE_C6_PAPERSIZE</code> | 
| ENVELOPE_CS_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.ENVELOPE_CS_PAPERSIZE</code> | 
| ENVELOPE_DL_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.ENVELOPE_DL_PAPERSIZE</code> | 
| ENVELOPE_MONARCH_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.ENVELOPE_MONARCH_PAPERSIZE</code> | 
| EXECUTIVE_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.EXECUTIVE_PAPERSIZE</code> | 
| FOLIO8_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.FOLIO8_PAPERSIZE</code> | 
| LEDGER_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.LEDGER_PAPERSIZE</code> | 
| LEGAL_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.LEGAL_PAPERSIZE</code> | 
| LETTER_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.LETTER_PAPERSIZE</code> | 
| LETTER_ROTATED_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.LETTER_ROTATED_PAPERSIZE</code> | 
| LETTER_SMALL_PAGESIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.LETTER_SMALL_PAGESIZE</code> | 
| NOTE8_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.NOTE8_PAPERSIZE</code> | 
| PRINTER_DEFAULT_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.PRINTER_DEFAULT_PAPERSIZE</code> | 
| QUARTO_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.QUARTO_PAPERSIZE</code> | 
| STATEMENT_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.STATEMENT_PAPERSIZE</code> | 
| TABLOID_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.TABLOID_PAPERSIZE</code> | 
| TEN_BY_FOURTEEN_PAPERSIZE | <code>Packages.org.apache.poi.ss.usermodel.PrintSetup.TEN_BY_FOURTEEN_PAPERSIZE</code> | 


* * *

<a name="SHEET_PANE"></a>

## SHEET\_PANE : <code>enum</code>
Panes of a sheet used in split panes


**Properties**

| Name | Type | Default |
| --- | --- | --- |
| LOWER_RIGHT | <code>byte</code> | <code>Packages.org.apache.poi.ss.usermodel.Sheet.PANE_LOWER_RIGHT</code> | 
| LOWER_LEFT | <code>byte</code> | <code>Packages.org.apache.poi.ss.usermodel.Sheet.PANE_LOWER_LEFT</code> | 
| UPPER_LEFT | <code>byte</code> | <code>Packages.org.apache.poi.ss.usermodel.Sheet.PANE_UPPER_LEFT</code> | 
| UPPER_RIGHT | <code>byte</code> | <code>Packages.org.apache.poi.ss.usermodel.Sheet.PANE_UPPER_RIGHT</code> | 


* * *

<a name="VERTICAL_ALIGNMENT"></a>

## VERTICAL\_ALIGNMENT : <code>enum</code>
Vertical alignments used in ExcelCellStyle


**Properties**

| Name | Type | Default |
| --- | --- | --- |
| BOTTOM | <code>Packages.org.apache.poi.ss.usermodel.VerticalAlignment</code> | <code>Packages.org.apache.poi.ss.usermodel.VerticalAlignment.BOTTOM</code> | 
| CENTER | <code>Packages.org.apache.poi.ss.usermodel.VerticalAlignment</code> | <code>Packages.org.apache.poi.ss.usermodel.VerticalAlignment.CENTER</code> | 
| JUSTIFY | <code>Packages.org.apache.poi.ss.usermodel.VerticalAlignment</code> | <code>Packages.org.apache.poi.ss.usermodel.VerticalAlignment.JUSTIFY</code> | 
| TOP | <code>Packages.org.apache.poi.ss.usermodel.VerticalAlignment</code> | <code>Packages.org.apache.poi.ss.usermodel.VerticalAlignment.TOP</code> | 
| DISTRIBUTED | <code>Packages.org.apache.poi.ss.usermodel.VerticalAlignment</code> | <code>Packages.org.apache.poi.ss.usermodel.VerticalAlignment.DISTRIBUTED</code> | 


* * *

<a name="createPrintSetup"></a>

## createPrintSetup() ⇒ <code>PrintSetup</code>
Creates a PrintSetup object that can be used in ExcelSheet.setPrintSetup() 
or to set the default print setup used when workbooks are created from
FoundSet or DataSet



* * *

<a name="createWorkbook"></a>

## createWorkbook([templateOrFileType]) ⇒ [<code>ExcelWorkbook</code>](#ExcelWorkbook)
Returns an empty ExcelWorkbook



| Param | Type | Description |
| --- | --- | --- |
| [templateOrFileType] | <code>String</code> \| <code>plugins.file.JSFile</code> \| <code>Number</code> \| <code>Array.&lt;byte&gt;</code> | either an existing Excel file as template or one of the FILE_FORMAT constants when creating empty workbooks |

**Example**  
```js
<pre>
// Create workbook and sheet
var workbook = scopes.svyExcelUtils.createWorkbook(scopes.svyExcelUtils.FILE_FORMAT.XLSX);
var sheet = workbook.createSheet("Test");

// Create style for the header
var headerStyle = workbook.createCellStyle();
headerStyle
   .setFont("Arial,1,12")
   .setFillPattern(scopes.svyExcelUtils.FILL_PATTERN.SOLID_FOREGROUND)
   .setFillForegroundColor(scopes.svyExcelUtils.INDEXED_COLOR.LIGHT_ORANGE)
   .setAlignment(scopes.svyExcelUtils.ALIGNMENT.CENTER);

var rowNum = 1;

// Create header row and cells
var row = sheet.createRow(rowNum ++);
var cell = row.createCell(1);
cell.setCellValue("Test 1", headerStyle);

cell = row.createCell(2);
cell.setCellValue("Test 2", headerStyle);

// Create some data and write to the sheet
var data = [[10, 35], [15, 47], [9, 22], [10, 33]];
for (var i = 0; i < data.length; i++) {
   row = sheet.createRow(rowNum ++);
   row.createCell(1).setCellValue(data[i][0]);
   row.createCell(2).setCellValue(data[i][1]);
}

// Create a style for the sum
var sumStyle = workbook.createCellStyle();
// Clone the default font, so we won't be changing the default
var font = sumStyle.cloneFont();
font.underline = scopes.svyExcelUtils.FONT_UNDERLINE.DOUBLE_ACCOUNTING;
font.isBold = true;

// Create formula cells at the bottom
row = sheet.createRow(rowNum ++);
cell = row.createCell(1);
cell.setCellStyle(sumStyle);
cell.setCellFormula("SUM(" + scopes.svyExcelUtils.getCellReferenceFromRange(2, 1 + data.length, 1, 1) + ")");

cell = row.createCell(2);
cell.setCellStyle(sumStyle);
cell.setCellFormula("SUM(" + scopes.svyExcelUtils.getCellReferenceFromRange(2, 1 + data.length, 2, 2) + ")");

// Write to file
var success = workbook.writeToFile("d:\\test.xls");
</pre>
```

* * *

<a name="createWorkbookFromDataSet"></a>

## createWorkbookFromDataSet(dataset, [columns], [headers], [templateOrFileType], [sheetNameToUse]) ⇒ [<code>DataSetExcelWorkbook</code>](#DataSetExcelWorkbook)
Creates an ExcelWorkbook from the given dataset<p>

If a template is provided, the dataset will be inserted in the given sheet



| Param | Type | Description |
| --- | --- | --- |
| dataset | <code>JSDataSet</code> | the dataset |
| [columns] | <code>[ &#x27;Array&#x27; ].&lt;Number&gt;</code> | the column numbers to be included in the sheet |
| [headers] | <code>[ &#x27;Array&#x27; ].&lt;String&gt;</code> | the text to be used as column headers |
| [templateOrFileType] | <code>String</code> \| <code>plugins.file.JSFile</code> \| <code>Number</code> | either file or media URL pointing to an existing Excel to be used as template or one of the FILE_FORMAT constants when creating empty workbooks |
| [sheetNameToUse] | <code>String</code> | when a template is used, this is the name of the sheet to be filled |


* * *

<a name="createWorkbookFromFoundSet"></a>

## createWorkbookFromFoundSet(foundset, dataproviders, [headers], [templateOrFileType], [sheetNameToUse]) ⇒ [<code>FoundSetExcelWorkbook</code>](#FoundSetExcelWorkbook)
Creates an ExcelWorkbook from the given foundset<p>

If a templateOrFileType is provided, the foundset will be inserted in the given sheet



| Param | Type | Description |
| --- | --- | --- |
| foundset | <code>JSFoundSet</code> | the foundset |
| dataproviders | <code>[ &#x27;Array&#x27; ].&lt;String&gt;</code> | the dataproviders to be used for the excel sheet |
| [headers] | <code>[ &#x27;Array&#x27; ].&lt;String&gt;</code> | the text to be used as column headers |
| [templateOrFileType] | <code>String</code> \| <code>plugins.file.JSFile</code> \| <code>Number</code> | either file or media URL pointing to an existing Excel to be used as templateOrFileType or one of the FILE_FORMAT constants when creating empty workbooks |
| [sheetNameToUse] | <code>String</code> | when a template is used, this is the name of the sheet to be filled |


* * *

<a name="getCellReferenceFromRange"></a>

## getCellReferenceFromRange(firstRow, lastRow, firstColumn, lastColumn) ⇒ <code>String</code>
Creates a cell reference (e.g. "A4:C92") from the given range

**Returns**: <code>String</code> - cellReference  


| Param | Type |
| --- | --- |
| firstRow | <code>Number</code> | 
| lastRow | <code>Number</code> | 
| firstColumn | <code>Number</code> | 
| lastColumn | <code>Number</code> | 


* * *

<a name="getRangeFromCellReference"></a>

## getRangeFromCellReference(cellReference) ⇒ <code>Object</code>
Converts a cell reference (e.g. "B4:AK234" or "C6") to an object holding first and last row and column



| Param | Type |
| --- | --- |
| cellReference | <code>String</code> | 


* * *

<a name="getWorkbook"></a>

## getWorkbook(original) ⇒ [<code>ExcelWorkbook</code>](#ExcelWorkbook)
Returns an ExcelWorkbook from the given file or media URL



| Param | Type | Description |
| --- | --- | --- |
| original | <code>String</code> \| <code>plugins.file.JSFile</code> \| <code>Array.&lt;byte&gt;</code> | path to the file, file or media URL |


* * *

<a name="isLoaded"></a>

## isLoaded() ⇒ <code>Boolean</code>
If true, all required libraries are present and the scope can be used



* * *

<a name="set"></a>

## set()


* * *

<a name="setDefaultPrintSetup"></a>

## setDefaultPrintSetup(setup)
Sets the default print setup used when workbooks are created from FoundSet or DataSet



| Param | Type |
| --- | --- |
| setup | <code>PrintSetup</code> | 


* * *

<a name="copies"></a>

## copies : <code>Number</code>
The number of copies



* * *

<a name="draft"></a>

## draft : <code>Boolean</code>
Whether it is in draft mode



* * *

<a name="fitHeight"></a>

## fitHeight : <code>Number</code>
The number of pages high to fit the sheet in



* * *

<a name="fitWidth"></a>

## fitWidth : <code>Number</code>
The number of pages high to fit the sheet in



* * *

<a name="landscape"></a>

## landscape : <code>Boolean</code>
Whether to print in landscape



* * *

<a name="mergedRegionType"></a>

## mergedRegionType : <code>Object</code>


* * *

<a name="noColor"></a>

## noColor : <code>Boolean</code>
Whether it is black and white



* * *

<a name="paperSize"></a>

## paperSize : <code>Number</code>
The paper size



* * *

