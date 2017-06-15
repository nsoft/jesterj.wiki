# Fault Tolerance

Fault tolerance is the property of gracefully recovering from a failure. In the case of search ingestion we primarily care about the case where some or all of the infrastructure suffers an ungraceful shutdown or disconnection.

## Shutdown

When a document is being processed it is initially read or received from a source. After it is read/received it spends some amount of time progressing through steps that conduct a variety of transformations, and enrichments. At one or more points the document, or information derived from the document is transmitted to one or more external systems. In our case the primary focus is transmission to a search engine, but transmission to multiple search engines, or to secondary systems may also be important. For example a document in a network file share might emit the extracted text from the document to a search engine for indexing, and write the full original document to a filesystem served by an http server as a source for the search results. 

In the event of a sudden shutdown, a document from the source flowing through such a pipeline might have been 

1. Undiscovered, and not (yet) processed in any way
1. Discovered and read, but not emitted to either the search engine or the http server
1. Indexed but not written to the http server
1. Written to the http server but not indexed
1. Fully processed and written to both the http server


## Disconnection
In a processing system comprised of multiple nodes cooperating to index a multiplicity of documents if one node looses network connection it's processing might be delayed indefinitely, and after some time it may be necessary to assume that the node has failed and shut down. The document must be restarted on separate nodes IF there is a complete path to success remaining in the system. 

A system that has lost a node has one of three possible states: 
1. Incapacitated - the lost node was the only node capable of certain processing feats required for all documents. No documents can be processed. This is a simpler case and can (mostly) be treated as if a full system shut down occurred.
1. Disabled - the lost node was the only node capable of certain processing feats required for some documents but not all documents. Some documents may be processed and others need to be delayed until the node returns.
1. Diminished - the lost node did not contain unique capabilities, and the system may have lost capacity but all documents may still be properly processed. In this case the challenge is to time out the processing of documents that were "in flight" in the lost node and if the lost node re-joins invalidate any processing that has already been restarted.