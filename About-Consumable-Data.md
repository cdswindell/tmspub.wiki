**Consumable Data**, formerly TMS, the **T**able **M**anagement **S**ystem, is a Java framework to efficiently manage and analyze tabular data. Its special ability is that it allows users to defined **_derived columns_**, **_derived rows_**, and **_derived cells_**, to perform _ad-hoc_ data analyses. Consumable Data provides a rich language of over 300 functions, or **nibbles**, in Consumable Data speak, (see below), as well as allows developers to **develop their own nibbles** to operate on standard or **custom datatypes** from within the framework. Existing Java code can be instantly transformed into _nibbles_ by using provided annotations, and new nibbles can be loaded at run-time when written in dynamic languages, like Python and Groovy. Through an integration with [Jasper Reports](http://www.jaspersoft.com), tables can be exported to a variety of print formats, including PDF, HTML, and RTF. Consumable Data allows Java developers to easily incorporate spreadsheet-like analytics capability into web and applet applications.

Consumable Data classes are performant and the project uses test-driven development to provide quality and code coverage. A rich API is provided that allows developers to easily and quickly integrate Consumable Data into other applications. Derivations are expressed as simple, algebraic expressions, such as "col 1 + col 2", or "(5 * col 3)/mean(col 2)". In the second example, the **mean** function is an example of one of the nearly 300 **nibbles** provided in the core Consumable Data framework. Of course, additional nibbles can be developed that are specific to custom data types and used in derivations just as easily as those built-in.

Several flavors of Consumable Data tables are available; standard tables, consisting of Consumable Data rows and columns, hybrid tables, where DBMS data and Consumable Data rows/columns can be combined, allowing _ad-hoc_ analyses of data managed in relational databases, and Log File tables, where structured log files and Consumable Data rows/columns can be combined. Full Javadoc and source are provided (_Javadoc is currently under development_).

## Why?
A C implementation of TMS was used to build several successful _table-based applications_ at Molecular Simulations during the mid '90s. These included the QSAR Workbench, the Cerius<sup>2</sup> Small Molecule workbench, and the overall Cerius<sup>2</sup> life science and material science platforms.

Table-based applications are those where the end user (**_not_** the developer!) needs to perform a series of analyses over a set of data interactively. The _exact_ analysis that will be performed at any given time isn't always known until the user begins to interactively _look_ at the data. To support _ad-hoc_ analyses, tools are needed that easily allow data to be derived from the objects themselves, and for that data to be transformed (scaled, normalized, massaged, etc.) and partitioned in real time. 

Applications like Microsoft Excel provide just such tools for numeric data, and business intelligence (BI) folks have become big users of such tools. However, the same need exists across all sorts of problem domains, but the data representation capabilities of Excel can't begin to handle complex, real-world objects like molecules, geometric shapes, electronic signals, etc.

Consumable Data provides developers with a framework to provide _ad-hoc_ analytics to the complex objects in their world. For example, the MSI QSAR application allowed researchers to easily build a table of molecules, then add columns of computations derived from those molecular structures. The familiar spreadsheet paradigm provided our end users with a simple environment to pick and choose the calculations they performed and to use standard numeric analyses tools (statistics, simple math, etc.) to gain information and insight from the results.

## Comparison to Spreadsheet Software
Consumable Data shares many features with popular spreadsheet applications, like Microsoft Excel, including:
* Cell-oriented,
* Has rows, columns, and multiple sheets,
* Table cells in the same row or column can contain different types of data (e.g., A1 is a number, B1 is a String), as well as can contain the result of a calculation (known as a _Derivation_ in TMS),
* Row, column, and cell formulas automatically recalculate when the data (table cells) on which they depend change,
* Supports grouping operations on rows, columns, cells, non-contiguous regions,
* Entering a new value into a cell replaces its current contents and removes any associated formulas, if present,
* Sortable.

Consumable Data differs from spreadsheets in several important ways:
* Table cells can contain any valid Java Object, including those defined by the Java JDK, as well as any custom classes your application provides,
* Formulas (derivations, or **nibbles** in Consumable Data speak) can be assigned to specific columns and/or rows, as well as to specific cells; whenever cells are modified that affect the column (row) derivation, the appropriate cells in the column (row) are recalculated as well,
* New functions can be registered (`Operator`) with TMS to operate on custom datatypes, and you can reference these functions column, row, and cell derivations,
* Functions can execute asynchronously and post results to the table when complete; cells that are dependent on such asynchronous calculations are put into a _pending_ state,
* Derivations that refer to pending cells will suspend until they are able to proceed (all pending cells are resolved),
* Support for _hybrid tables_, where DBMS data and _ad-hoc_ derivations can be combined,
* The numeric precision (number of significant digits) for derivation results can be specified,
* Supports custom row and column sorting (`Comparator<Cell>`),
* Cells can be constrained to specific data-types,
* Cell validators (and transformers) can be defined to help ensure data integrity,
* Event listeners are supported and can be registered on tables, rows, columns, and cells.

Over 300 general math, comparison, logical, trigonometric, statistical, and regression functions are provided; click [[here|Builtin Operators & Functions]] for the complete list. Note that new operators and functions are added on a frequent basis.

## History
Consumable Data is a Java rewrite and object-oriented expansion of the C-based TMS Tables subsystem that was a key engine in the Molecular Simulations Ceris<sup>2</sup> Molecular Modeling, and [QSAR Workbench](http://accelrys.com/products/qsar-workbench/index.html) software. It provided a framework to develop several table-based applications that generated millions of dollars of revenue for the company, and provided the key data structures used to manage the atoms and bonds tables for molecule objects.

Going further back in time, the TMS work at MSI was based on the Prophet
software developed by BBN under contract to the NIH in the 1980's. Prophet provided life science researchers with software to build spreadsheets and graphs years before the introduction of VisiCalc, and decades before Microsoft Excel entered the market. But in that Prophet only ran on a DEC System 10 (a computer that too more room than a house to contain), and used Tectonic 4010 storage tube terminals for input and output, the software never became a commercial success...

That said, some of the concepts Prophet brought to the table, like table-based application development, interactive data analysis, make graph from table capability, real-time summary statistics, programatic extensibility, and modeling of real-world objects (like molecules), were groundbreaking.

## Acknowledgements
I would like to thank [Harold Perry](http://www.linkedin.com/pub/harold-perry/0/341/9a5), who introduced me to the Prophet project and remains a dear friend, and the folks behind the [NIH Prophet project](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC338184/) for providing me with the inspiration for the concept of `derived columns` and the overall paradigm of table-based applications. 

I'd also like to thank [Bill Poitras](http://www.linkedin.com/pub/william-poitras/18/3b8/b20) and [Rick Giaimo](https://www.linkedin.com/in/richardgiaimo) for their help and development assistance at Molecular Simulations (now [BIOVIA](http://accelrys.com)) where the original TMS software was designed and implemented. Those days and the software we produced continue to represent some of the highlights of my professional career.

I'd also like to thank the folks at [[Snowplow|https://github.com/snowplow/snowplow/wiki]], from who's great wiki I "borrowed" several great ideas for the [[TMS wiki|https://github.com/cdswindell/tmspub/wiki]]!