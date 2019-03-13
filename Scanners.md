Scanners are an entry point for data into the ingestion DAG. There may be more than one entry point, though this is intended for re-use of logic with multiple data sources and not for any form of merging/joining/sorting operations.

# Available Scanners
## JdbcScanner
This scanner polls a jdbc connection using a supplied query and scrolls through the results, and when new or changed rows are detected it creates a Document object containing a field for each column in the results.

## SimpleFileWatchScanner
This scanner initially walks the filesystem from the specified root and examines all sub-folders looking for files. Each file is loaded into the ingestion DAG as a Document. During this initial walk a series of watches are also created that will submit new/modified documents to the ingestion DAG as they appear on the filesystem. This scanner ingores the poling interval setting, and submits changes as soon as they are detected.

# Writing Scanners

A scanner is more complicated than writing a Document processor. The scanner generally needs to provide code to actively poll a system for changes, listen for events, or perhaps both. Scanners will be an area of ongoing development so you can expect to see changes. Some changes across major versions may require you to adjust your code. That said, the following may help future proof your Scanner

* Extend ScannerImpl.java and ScannerImpl.Builder.java (both of which are abstract) 
* Scanners MUST set an id on the document. 
* It is a good idea to use an ID that your scanner could parse to locate and re-feed the document. This is expected to be required for fault tolerance features in 1.0
* Please note the calls to super class in the builder methods such as batchSize() and the use of a getObject getter. You should override this getObject method to ensure that your builder's object is updated.
* 1.0 release may move some of the infrastructure you see in SimpleFileWatchScanner up to the parent class.


