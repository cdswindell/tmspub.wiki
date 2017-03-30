The Consumable Data software is being released to the open source community to help others build powerful table-based applications. We are proud to help develop tools and frameworks that allow others to focus on their application content and building software to help real people to real work.

## Contributing
To get involved, share your ideas, and collaborate with us, head to our [[Contact|Talk to us]] page and 
connect with us via Skype, Github, or Email.

## Improve Consumable Data
* [[Github Issues|https://github.com/cdswindell/tms/issues]] - report bugs and make feature requests
* Chat with us on Skype or Email, see our [[Contact|Talk to us]] page for details
* [[Consumable Data Wiki|https://github.com/cdswindell/tms/wiki]] - fork it to contribute tips, use cases, and documentation

## Current Status
Check here to see the current development status and where resources are being focused. This information will be updated as appropriate.
***
In March, 2017, support for SalesForce was added. This was accomplished by supporting the Reliersoft ([[reliersoft.com|http://reliersoft.com]]) SalesForce JDBC driver.
***
In March, 2017, REST API support was added that allows remote systems to _push_ data into table cells.
***
In March, 2017, Excel Tables were added. An Excel Table allows a sheet in an Excel workbook to be wrapped by a Consumable Data table. New rows and columns can be added, and derivations can be created that refer to the Excel rows and columns.
***
In December, 2016, Filtered Tables were added. A filtered table allows a table subset to be operated on as if it were a real, live table itself.

Also, JSON support was enhanced. Table rows and columns can now be filled from a JSON object, and JSON objects can be created from individual rows and columns.
***
In November, 2016, ported the Java 8 codebase to Java 7.
***
In March, 2016, Moving Statistics were added, e.g., moving average, moving median, moving maximum, etc. An arbitrary window size is specified that defines the number of samples to use in the statistic calculation.
***
In March, 2016, Time Series derivations were introduced. Time Series are row/column derivations that add a new column/row to the table at a scheduled interval and then perform their calculation in those new cells. Typical applications include monitoring security prices throughout the day and taking periodic instrument readings, like temperature.
***
In February, 2016, support was added for the @RegisterOp annotation. When applied to a Java class, this annotation makes all non-void public methods available as nibbles (functions) that can be used in derivation expressions. This allows developers to leverage the code they write to support their custom objects directly within Consumable Data rather than have to write extra code to make them available. The annotation can also be applied to constructors to allow objects to be created from derivations, and can be applied to methods to specify if the method should be called synchronously or asynchronously.
***
In December, 2015, implemented a new table type, `LogsTable`, that allows text log files with a fixed format to be manipulated as tables. Similar to `RDBMSTable`, the table rows, columns, and cells that contain the log file data are write-protected, but other table rows and columns can be added, and derived rows, columns, and cells can be created that use the log data as input.
***
In December, 2015, implemented periodic derivation recalculation (scheduled derivations that automatically recalculate periodically).
***
In November, 2015, a basic web visualizer was implemented using PrimeFaces and JSF 2.2. Development was done using the WildFly application server, V9.02.
***
In November, 2015, support was added for Python/Jython integration. It is now possible to code TMS functions as Groovy classes and use them as operators in TMS derivations. Also, Cell transformers and validators can be implemented in J/Python. See the [TableContext Javadoc](http://cdswindell.github.io/tms/doc/index.html?org/tms/api/TableContext.html) for specifics on the supported operations.
***
In November, 2015, support was added for RESTful web service consuming operators. The abstract class `RestConsumerOp` was added that contain support for submitting REST API requests and parsing the resulting JSON return values. `RestConsumerOp` also showcases the pending derivation calculation abilities of TMS, as the REST API calls are made asynchronously and update the table where they are used when complete. Upon completion, other derived
values that are dependent on the results of the RESTful calls are calculated automatically.

As an example, `StockTickerOp`, which is in `org.ms.api.utils`, implements a stock ticker operator which uses the Google Finance RESTful API `http://finance.google.com/finance/info`. This allows a user to set a column derivation to `ticker(col 1)`. The response is to fill the derived column with the current stock prices for the ticker symbols found in `col 1`.

A unit test was added that extends `RestConsumerOp` to create an operator to convert currency values from one country to another. The operator uses web services provided by [Currency Layer](https://currencylayer.com), allowing a derivation like `curConvert('USA', 'EUR', col 1)` to perform currency conversions on the amounts in `col 1` from USD to the Euro.
***
In November, 2015, support was added for reading and writing tables to disk (and to/from `OutputStream`/`InputStream`). Also, support for `XML` import/export was added.
***
Also in October, 2015, Groovy support was added. It is now possible to code TMS functions as Groovy classes and use them as operators in TMS derivations. See the [TableContext Javadoc](http://cdswindell.github.io/tms/doc/index.html?org/tms/api/TableContext.html) for specifics on the supported operations.

You can also use Groovy to define cell validators and transformers. This allows you to specify data validation and transformation logic in Groovy.
***
In October, 2015, support was added to import and export Microsoft Excel files. Based on the [Apache POI Project](https://poi.apache.org) this powerful addition allows complete Excel workbooks to be imported into TMS, with separate sheets imported as discrete tables, and individual tables as well as all tables in a table context to be exported to an Excel workbook. Thanks to POI, support for both XLSX (modern Excel) as well as XLS (legacy Excel) was  implemented.

The Excel integration includes support for mapping Excel functions to TMS functions, and visa versa. This means that when you import a workbook into TMS, or export a table/table context to Excel, derivations and formulas are also transferred (and translated). 

At present, over 100 Excel functions are mapped to TMS, and visa versa. This includes:
* basic math functions (pow, sqrt, etc.)
* trig functions
* basic stat functions (mean, median, skew, etc.)
* string/text functions
* logic functions (if, isError, IsText, etc.)
* time value of money functions

Future work will also provide support for several Excel distributions.

***
In September, 2015, [Jasper Reports](http://community.jaspersoft.com/project/jasperreports-library) was integrated. At this point, tables can be exported to:
*  PDF
*  HTML
*  Microsoft Word DOC and RTF files

Support was also added to import and export table data from/to CSV files, thanks to [Apache Commons CSV](https://commons.apache.org/proper/commons-csv/).

***
In April, 2015, support was added for _hybrid tables_. Hybrid tables allow data in a relational database to be "enhanced" by adding derived rows and columns, outside of the DBMS. The developer needs only provide a JDBC-style connection string and am SQL query to retrieve data. The resultant result set is used as the base for the TMS table, after which, additional rows and columns can be added through the regular APIs. 

See the [Javadoc](http://cdswindell.github.io/tms/doc/org/tms/api/factories/TableFactory.html) on the DBMS Table Creation factory methods for the APIs to create hybrid tables.

***

Work began on the Java implementation of TMS in early November, 2014. It was "released" as a public Github project on February 24, 2015. Initial functionality includes:
* Complete APIs to create and manipulate Table Contexts, Tables, Rows, Columns, Subsets, Derivations, Table Cell validators and transformers, and Event Listeners
* Rich library of math, trigonometric, statistic, and distribution functions, as well as data transformation and linear regression support (click [[here|Builtin Operators & Functions]] for an expanded list).
* Configurable thread pools in which pending derivations can execute, and listeners are fed events
* APIs to create and register new table operators and to overload existing operators to support derivations on custom Java datatypes
* Maven support

## Future Development Plans
There are three major development goals for the near term:
* Develop complete [Javadoc](http://cdswindell.github.io/tms/doc/) for all existing APIs
* Basic Web Server functionality to simplify inclusion in SaaS applications

Longer-term development goals include:
* implementation of advanced regression and modeling methodologies