# Fault Tolerance (WIP)

Fault tolerance is the property of gracefully recovering from a failure. In the case of search ingestion we primarily care about the case where some or all of the infrastructure suffers an ungraceful **shutdown** or **disconnection**. Additionally we will want to handle cases involving **errors** during processing.

** NOTE: this document is not fully implemented until [Issue #84](https://github.com/nsoft/jesterj/issues/84) is resolved **

## Shutdown

When a document is being processed it is initially read or received from a source. After it is read/received it spends some amount of time progressing through steps that conduct a variety of transformations, and enrichments. At one or more points the document, or information derived from the document is transmitted to one or more external systems. In our case the primary focus is transmission to a search engine, but transmission to multiple search engines, or to secondary systems may also be important. For example a document in a a back end filesystem or CMS might be read, and processed by JesterJ. The plan with which JesterJ is configured might include a step to emit the extracted text from the document to a search engine for indexing, and another step to ftp the original document to a filesystem served by an http server that will be linked in the search results. 

A Shutdown is an event in which a node or service/step in the system quits **with notification** of its departure. The node/step shutting down may wait to _drain_ all, some or none of presently queued work. In the event of a shutdown with incomplete draining of processing tasks, a document from the source flowing through such a pipeline might have been: 

1. Undiscovered, and not (yet) processed in any way
1. Discovered and read, but not emitted to either the search engine or the http server
1. Indexed but not written to the http server
1. Written to the http server but not indexed
1. Fully processed and written to both the http server and the search engine

The key aspect that distinguishes shutdown however is that we are notified that there is a need to clean-up, and direct work elsewhere. There is potential for a shutdown to be temporary, but except in the case of very short temporary shutdowns, there is no advantage in treating this case specially.


## Disconnection
Disconnection is similar to shutdown except the system that becomes disconnected has no opportunity to notify any other system of its unavailability. Such a situation may be limited to inability to accept or emit documents, but more frequently the system is entirely disconnected. Since latency is normal and in small quantities does not indicate a disconnection, there needs to be a response latency threshold, which when exceeded generates an event indicating the loss of the node. Once this event is generated the response will be similar to a shutdown with zero drain. 

Imagine a processing system comprised of multiple nodes cooperating to index various documents. If one node looses network connection, its processing might be delayed indefinitely. After some time, it may be necessary to assume that the node has failed and ensure that documents are not sent to it. The document must be restarted on separate nodes IF there is a complete path to success remaining in the system. 

A system that has lost a node has one of three possible states: 
1. Incapacitated - the lost node was the only node capable of certain processing feats required for all documents. No documents can be processed. This is a simpler case and can (mostly) be treated as if a full system shut down occurred.
1. Disabled - the lost node was the only node capable of certain processing feats required for some documents but not all documents. Some documents may be processed and others need to be delayed until the node returns.
1. Diminished - the lost node did not contain unique capabilities, and the system may have lost capacity but all documents may still be properly processed. In this case the challenge is to time out the processing of documents that were "in flight" in the lost node and if the lost node re-joins invalidate any processing that has already been restarted.

Additionally, any of the above states might be temporary or "permanent" (here permanent refers to any condition where the system must await manual intervention by a human, i.e. until the missing node can be restarted). In the event that the capabilities are the result of the assignment of steps to particular nodes those steps could be reassigned to remaining nodes, and in the event that an auto-scaling scheme is in use, new nodes may be started to compensate. However if the steps require specific hardware or software that is not available, or for which additional licenses are not available, starting new nodes may not be an option (making the above states permanent).

## Errors

The third type of fault that may be experienced is an error at the document level. This is distinguished by the fact that the problematic condition is not detectable until an attempt is made to process a document. Such errors may be "universal" or "document specific" meaning that in the former case the error will occur for a set of documents delimited exclusively by a time period in which processing is attempted, or in the latter case a set of documents defined by some other criteria, such as PDF documents that have been encrypted. Additionally, errors may be considered either transient, or permanent. Thus we can draw a set of quadrants like this:

```
             | Transient | Permanent |  
-------------+-----------+-----------+
Universal    |     A     |    B      |
-------------+-----------+-----------+
Doc Specific |     C     |    D      |
-------------+-----------+-----------+
``` 
Some examples of each quadrent are:

 - A. Timeouts due to overloaded local processor; Failure to write to the search engine due to network outage; External database down or overloaded;
 - B. Incorrect configuration resulting in Exception or inability to connect.
 - C. External source for Geo Coding unavailable (if not all documents require geo-coding); 
 - D. Encrypted PDFs for which text cannot be extracted; Documents missing a required field leading to an Exception; Documents with malfomred data i.e. unclosed tags in XML

Quadrants A and D are most common with C usually being essentially the same as A, but for a service only required by a subset of documents. Quadrant B usually represents a programmer or configuration error. Furthermore if the errors are universal and permanent then all documents fail to be written to one or more outputs. 

Permanent errors generally require human interaction for resolution. A well designed system should identify such errors when possible, attempt to notify the relevant humans, and not waste resources re-attempting processing. On the other hand a document experiencing a transient error should be re-attempted after a delay. 

Finally, to bring the discussion full circle, one can think of a document that entered a processing stage and never exited due to a shutdown or disconnection as having experienced a universal, transient error condition. (Quadrant A) Thus our key tasks in fault tolerant indexing are detecting/categorizing errors, marking/tracking documents for retry or preventing hopeless retries, and of course communicating errors to the humans in charge.

The net result of the foregoing is that from the perspective of the document we only need to handle two cases Transient errors (where the document should be processed again at the next available opportunity) and permanent errors where the document must not be processed again (at least not until a new version of it is provided).

From the perspective of the system and routing of documents we will want to (eventually) detect and adapt to shutdowns and unavailability.

### Fatal vs Nonfatal Errors
There are perhaps cases where a processing step is unable to complete all it's prospective tasks, but having the document arrive in the index partially processed is better than having the document not be searchable at all. For the purposes of this discussion we only consider fatal errors where processing was halted. A notification and monitoring infrastructure might be contemplated later to facilitate handling of these cases (i.e. queuing the document again). For the near term handling of non-fatal exceptional cases will be handled by the user's custom processors, and not the FTI infrastructure.

## Error Detection

### Programer Detection
In the simplest cases, the nature of the error is anticipated and diagnosed in code by the author of a particular Document Processor. In this case the programer should be able to effortlessly identify whether or not the error is transient or permanent. By definition a document with a permanent error must never be re-processed unless it has changed in some fashion. The system might detect this change (by a change in the hash code) or an administrator may wish to signal this change directly with a command specifying that the document should be reprocessed.

### Heuristic Detection - Repetition
In the face of an error that is not specifically anticipated by the programer, the error type may be initially assumed to be transient and the document automatically resubmitted, possibly after a delay. After the same document produces the same error for a certain number of attempts exponential back off may be required, but eventually it may be declared to have an unknown fatal flaw and marked as failed. Subsequent ingestion then requires a human to examine and resubmit the document.

### Huristic Detection - Timeout
If a document starts processing in a stage, and does not exit the stage in a timely manner it may be declared failed. In this case processing must be interrupted before the status indicating failure is set for the document. Otherwise the document might be omitted just after the status was set creating a duplicate processing of the document. 

# Document Status Tracking

The notion that a document has a singular status is a reduction from the trivial case of a perfectly linear pipeline for a particular document. In truth, the document itself is entirely unimportant. What is important is the execution of steps that have an possible external side effect.

## External Side Effects
This is the more common case where the important effect is an output to a system external to the JesterJ system. Common examples would be:
* Indexing the document into a search engine
* Placing an event on a queue notifying external listeners of the document's availability
* Archiving a copy of the original document to a file system or other store.
* Initiating an incremental update to corpus statistics every Nth document.


## Types of Side Effecting Steps
There are 3 possible levels of side effect which we will refer to as SAFE, IDEMPOTENT and POTENT.
 - SAFE steps are ones that have no side effects. These steps do not need to be tracked for fault tolerance.
 - IDEMPOTENT steps are ones that do have a side effect but can be repeated any number of times. The order of a set of IDEMPOTENT steps is important but if the same idempotent steps are performed in the same order the result should also be IDEMPOTENT. In JesterJ step order is only guaranteed within a particular path through the plan's DAG, so there's no need to track order of execution for the purposes of fault tolerance. Designing a processing plan with execution order dependencies across disparate paths through the DAG is a failed plan design.
 - POTENT is a term I am coining for this discussion to take the place of the cumbersome and verbally confusing "NON-IDEMPOTENT". This refers to any step which must only be executed once for a particular document, such as a step that invokes an API that incurs a usage fee, or increments a persistent value. 

It is important to note that the handling of POTENT steps is very closely tied to the notion of document identity and the built in data derived hash codes that drive our default fault tolerance indexing implementation will consider versions of a document to be distinct documents (i.e. if you update a word doc with new formatting elements, it would change the hash code and therefore be handled as a novel document.

## Constraints on step ordering
It is impossible to guarantee proper handling of a document in a fault tolerant manner in any case where a non-safe step follows a POTENT step unless the POTENT step can be skipped. Therefore it is also important to track whether or not the step is
 - MUTATING - the document is altered and the output of the step differs from the input, including steps that produce children
 - PRESERVING - the document is unaltered and the output of the step that will be handed to the next step exactly matches the input, drop or otherwise  ignore the document.

Fault tolerance is not possible if a step that is both POTENT and MUTATING step is further processing. The use of any such step might be considered an anti-pattern since there is no point in causing mutations that will not be recorded somewhere, and if the mutations are made in advance of persistence, they could have been a separate step. Good step design will choose between either POTENT or MUTATING, but not all systems need fault tolerance so this will only result in an error if fault tolerance is enabled and a step that is both POTENT and MUTATING is has successor steps.  

## Child Documents
Another common aspect of document processing is the need to split documents into child documents. A parent document cannot be considered complete unless all children (or children's children) have completed. It is necessary to track both the child document id (to ensure children are not processed twice by POTENT steps) and the parent ID (to ensure that parent documents are re-ingested if some children have not been processed). This becomes even more complex if children can be further split int sub-children. This type of design could easily crop up if single large XML, CSV or JSON documents need to be represented as a complex set of documents in an index. 

### Identifying children uniquely
To handle arbitrary layers of children it is necessary to to track:
 - id  (the current doc)
 - original id (the source document)
 - The hash of the original document to distinguish children generated by other versions of the same original.

The original ID can be used to fetch the original source for reprocessing, and coordinate the reprocessing of sibling or otherwise related documents. This coordination is important because if a million line CSV is meant to create a million documents in a search index, and processing fails after only 100k docs are in the index, we want to neither reprocess those 100k nor do we want to trigger a reprocessing of the entire CSV for every inflight document that was dropped (we should only reprocess the CSV once, not hundreds or thousands of times!). To avoid wasted reprocessing, upon detecting a failed child document we will need to gather all records for children of the original and ensure that the re-feed of the original marks all related failures as in progress. 

### Completing the parent document.
This is a really thorny problem involving collecting the statuses across many children (possibly across multiple generations of document splitting). To handle our million line CSV hypothetical above, and imagining one column of the CSV contained a JSON structure that implied multiple levels of sub-children we would need to find the set of successful and unsuccessful children, and the parent record. To succeed we need to consider the following:
 - We must mark all failed children as processing in a single atomic operation.
 - We need to ensure that children already processed are skipped. 
 - For correct end results all POTENT steps must identify and exclude previously successful children.
 - Though not necessary for correctness, to reduce load we also likely want to skip all SAFE and IDEMPOTENT steps for previously successful documents.

So the basic step infrastructure will want to filter previously successful children as soon as they are detected.

## Merging and Sorting documents
We will not attempt to handle merging and Sorting of documents across the DAG. This type of design is a major anti-pattern because it implies a retention of arbitrary numbers of documents. Such tasks must be handled outside of JesterJ in a DBMS or other system designed to hold large sets of data and perform calculations on sets of data efficiently. JesterJ is not a database and will not try to support database operations. Systems like this will likely require custom code to stash intermediate states in a store that can perform these operations, and then initiate a second plan for further processing, or at least be read by a second input/source step (scanner) in the plan.

# Pseudo Code

## System Shutdown

There is no special code to run on system shutdown. Since it is not acceptable to loose anything if we experience a loss of power at the physical hardware level, taking any precautions on shutdown can only mask the flaws we want to fix. Every shutdown should be a kill -9.

## System Startup

Based on the foregoing shutdown goals we must not make assumptions regarding the state when we shut down.
````
parseArgs()
if (argsIndicateStartProcessing()) {
  initializePersistentStore()
  plan = loadPlan()
  analyzePlanToFindPotentSteps() // identify outputs
  analyzePlanToFindScanners()    // identify inputs
  incompleteProcessing = queryPersistentStoreForIncompleteDocs() // in progress and transient errors
  origDocs<doc,children> = groupByOriginal(incompleteProcessing)
  origDocs = sortByOrigDocScanTimestampAsc(origDocs)  // process in same order as previously seen.
  for(origDocs:originalDoc) {
    scanner = original.lookupScanner(plan);
    potentSteps = scanner.ListPotentSteps()

    // all steps skipable for successful children
    successfulChildren = filterForSuccess(originalDoc.getAllDescendants())
    for(successfulChildren:child) {
      for(potentSteps:step) {
        originalDoc.addSkipablePotentStep(child,step) 
      }
    }

    // only some step skipable for partially successful children
    partialSuccessChildren = filterForPartialSuccess(originalDoc.getAllDescendants());
    for(successfulChildren:child) {
      for(potentSteps:step) {
        if(previouslyCompleted(child,step)) {  
          originalDoc.addSkipablePotentStep(child,step) // map of child -> list<step> on doc
        }
      }
    }

    // Note, above two loops potentially combined, but shown for clarity
    
    markInProgress(original,original.getAllDescendants())
    original.lookUpScanner().reprocess(original)
  }
} else {
  // do plan visualization, reporting, whatever other operation
}
````

## Step Processing
````
doc = queue.takeDoc()
skipableSteps<child,[step]> = doc.getSkipablePotentSteps()
skipableStepsThisDoc = skipableSteps.get(doc.getId())

if (notEmpty(skipableStepsThisDoc) {
  reachablePotentSteps = thisStep.downStreamPotentStepsAndSelfIfPotent() 
  downStreamStepsToProcess = reachablePotentSteps.removeAll(skipableStepsThisDoc) 
  if (notEmpty(downStreamStepsToProcess)) {
    processDoc(doc)
  } else {
    skipAlreadyProcessedDoc(doc) 
  }
}
````

# IGNORE BELOW THIS POINT

******************* Under revision below this point not yet revised.

## Key questions
The goal is to ensure that data is never lost. By lost, we mean that the disposition is unknown. Dropping data that is fine so long as we can know that this was done, and why. Generally when a system or transient failure occurs, we need to restart processing for any documents fed (or due to be fed) during the interruptions. Since the only entry point into the system is a scanner, processing must be started from the beginning. Once restarted, it may be necessary to avoid repeating POTENT steps, but only if the document is identical to the previous processing. 

Thus, we need to track enough information to answer these core questions **on a per scanner basis**:
 - Does this version of this document need to be processed.
 - Which documents have been started but not completed?
 - Which documents have experienced transient error?
 - What non SAFE steps have not yet been completed for Document X (things still undone)?
 - What POTENT steps have already been completed for Document X (things we must not redo)?
 - Have any of the steps in the plan changed fundamentally (are prior records of processing still valid).
 

Additionally these informational questions might be useful to answer for debugging/troubleshooting
 - Has this scanner ever processed Document X before?
 - How long has it been since the document was processed?
 - What steps with external side effects have completed processing for document X?
 - What steps with external side effects were previously bypassed by document X? 
 - Which documents failed with a fatal error?

This also implies that we must be able to answer the following questions about the steps in a plan. These questions are not answered by a query to persistence, but by introspection of the plan, steps and processors.
 - Is the step non-SAFE (either IDEMPOTENT or POTENT)?
 - Is the side effect of the step POTENT?
 - Which side effecting steps are reachable from a particular step.

Finally, we need to be able to answer the above questions even if the original document is split into multiple children documents (i.e. returning more than one document from the DocumentProcessor).

## Queries and Table Design
With Cassandra as our persistent store we don't want to treat it like an RDBMS where one normalizes data and varies queries to suit the questions. We should design a table to efficiently answer each particular question we want to ask. Thus this section will exposit the appropriate table for each mandatory question above. Since eventually JesterJ should be able to run more than one plan at a time, the plan identifier/name must be part of the primary key for every table we track.

### Question 1: Does this version of this document need to be processed?

This question occurs when we need to determine if a document encountered by the scanner already had its current version indexed. This only concerns source level parent documents and thus the table can be relatively simple. Setting the status for parents based on children is complex task, but one that merely writes into this table. 

#### Typical Query: Indexing
```
SELECT hash, status from jesterj.doc_version_status WHERE docid='foo' AND scanner='bar' AND hash='deadbeef1234cafebabe'
```

#### Additional Query: Troubleshooting

````
SELECT scanTime, status, message from jesterj.doc_version_status WHERE docid='foo' AND scanner='bar' AND hash='deadbeef1234cafebabe'
````

#### Table supporting above queries
```
CREATE TABLE IF NOT EXISTS jesterj.doc_version_status(
          docid     text,
          scanner   text,
          plan      text,
          hash      text,
          status    int,
          message   text,
          modTime   timestamp,
          scanTime  timestamp,
          PRIMARY   KEY (docid, scanner, plan));
```
This table will be queried by the primary key, the scanner and the plan. The hash and the modTime columns are optional and support either mod-time based re-indexing or hash based reindexing. The status indicates the document status (see below). The message column is to record any error message or if successful the name of the last successful step for informational purposes. The scanTime is only for long term cleanup purposes, and for reference during troubleshooting. It should be updated every time a document matching this key is scanned by the scanner named in the key. Systems running continuously in non-batch situations may wish to have scheduled removal of old records if there is a point after which documents will no longer be encountered by the scanner, or a re-feed of documents older than a given date is desired. This table is not designed for such deletes but other tables below will be and have sufficient information to build a key with which to delete fro this table. This is not efficient for deletion but this should also be an infrequent and carefully throttled operation.

### Question 2: Which documents have been started but not completed?

This question is typically asked on system startup to identify documents that were inflight when the system shut down (or crashed). These documents need to be re-set to a status that will re-feed them. Additionally, there will be a need to skip POTENT steps that have been executed already, but that is dealt with by another question.

```
```



We need the following information about a document
 - Document identifier *
 - Parent Document Identifier*
 - Ancestor Id Hash *
 - Scanner source *
 - is it Synthetic (created by a step not a scanner)+
 - Document status+
 - Hash string for the document data 
 - Source modification date
 - Document processing start 
 - Last step completed
 - Last step completion time
 - Message

    \* These fields form the primary key for the record

    \+ These fields will need an index perhaps

### Document Identifier 
In JesterJ The identifier normally is a url/urn denoting the source document, possibly with a fragment part that relates to the internal system ID in the source system. 
### Hash String
This is an existing feature, whereby the source data is automatically hashed if change detection is turned on by building your scanner Impl class with .rememberScannedIds(true).detectChangesViaHashing(true)
### Scanner 
This is the name of the scanner that created the document.
### Status
The field carrying the primary information for this table. Values will be discussed below.
### Source Mod Date
Some document sources will be able to provide a modification date (http, file system, etc). In these cases an initial check of the mod-date can be much more efficient than calculating a hash on the contents. Since not every source provides this it may be left null when unavailable.
### Processing start
A date field primarily carried along for informational/debugging purposes.

## Document Statuses
We want to track the following status conditions for a document:
 - DIRTY : The document has been identified as requiring indexing. This may be a new document never seen before, or a document that has changed, or a document that was started, but not completed. System startup reverts all incompletely processed documents to DIRTY
 - PROCESSING : The document has been introduced to the pipeline not completed all eligible side effecting steps 
 - ERROR : The document has failed to reach one or side effecting steps, but might still be successful if reprocessed. This corresponds to a transient error condition. For permanent errors, where the document needs to be subsequently ignored, the DEAD status should be used  
 - BATCHED : The document processing has been completed at a terminal processor, and the document will be transmitted when enough other documents are available. This is treated similarly to PROCESSING in all respects, but is potentially useful for debugging.
 - INDEXED : The document has been sent to the all external systems, but the document is not yet visible in all destination systems. All side-effecting steps have completed with INDEXED, SEARCHABLE or UNREACHABLE status. In older versions of solr, the document might still be lost if solr crashes before commit. Later versions of solr (5+ I think) have a transaction log and guarantee that delivered data will not be lost. Any destination system providing such a guarantee can skip this status. Support may be added in the future for a callback mechanism whereby the downstream system is able to notify JesterJ that it has completed the commit.
 - SEARCHABLE : Users can run searches and find the document, and all side-effecting steps have completed with SEARCHABLE or UNREACHABLE status. Note that this notion is notwithstanding any security schemes, or ACL controls, and only relates to whether or not a user with 100% full access to all data in the destination can see the document. It is important to note that the document may be seen by end users BEFORE this status is set if other processing is slow and other side effects have not yet completed. This presence of this status for the document affirms availability but it's absence does not confirm unavailability in any particular system. This is not meant to provide a distributed transaction. 
 - DECLINED : the document has been intentionally declined for further processing. Scanners may still re-feed the document in the future if the hash changes, but the document will not be passed to subsequent steps, and will not be visible in the search index or any other downstream external outputs. A dropped document may have been emitted by prior side-effecting stages, and such a case is not considered an error. The last step completed should be the step that set the dropped status in this case.
 - DEAD : The document experienced an error that is deemed to be permanent, and should not be reprocessed unless a change is detected.

These statuses are an ordered progression and should be represented by a series of integers in the persistence layer to facilitate program logic. The status for the document record should always be the minimum of the statuses in the side-effecting end points. Keeping this value in sync with the relationship records is the responsibility of the JesterJ System and never exposed to authors of DocumentProcessor implementations.

# Document Side Effecting Step Relationships
We also need to track the following information about the relationship between a document and the side-effecting stages in a plan.
 - Doc identifier *
 - Hash string for the document data *
 - Scanner source *
 - Step Name *
 - Document processing start (for 
 - Document Status
 - Last precursor step routed
 - Last Routing Time
 - Message

The first three are duplicates above and in addition to the step name form the primary key. When a scanner reads in data and creates a document it must create one such relationship for the document and every downstream side effecting step. The relationship is then updated as side effecting steps handle the document or are bypassed (the router for a step sends the document down a path that no longer leads to the side effecting step). 

### Step Name
The name of the step involved in this relationship
### Document Processing Start
Carried over from the document for reference/troubleshooting
### Processing Required
This is the work horse of this record. It is a boolean value that is set to true initially and false if the step successfully emitted the document's intended side effect, or if the document passed a point where it no longer can reach the step in this relationship. This flag ultimately controls whether or not a document being reprocessed should be routed down a particular branch of the DAG. 
### Document Status
This contains the same values as the status on the Document record, but must always be >= to the Document Status (in the enumerated progression above). All Router implementations should always refuse to pass Documents to steps where the down stream side effecting steps all have a status >= SEARCHABLE.
##Last Routed Step
A field containing the name of the step presently processing the document. Note that because Plans can only form a DAG, and routers must never pass the same Document instance to multiple steps, the path of any one document through the system is linear. Splitting and children complicate matters are discussed near the end of this page.
### Last step completion time
When the last routing event occurred. This is useful for determining timeouts
### Message
An informational/debugging field into which error messages can be reported.

# Query and Table Design
Revisiting the Document questions above, we can now write **pseudo code** forms of the queries we want to run.

## Core Queries
### 1 - Which documents found by this scanner have been started but not yet completed?
This is the core question for recovering from a system shutdown on a node containing a scanner. 

```
select from documents where status < indexed and scanner = ?
```
This query will want to filter on scanner and status.

### 2 - Which documents have experienced a transient error? 
This question should be asked on a periodic basis by the scanner infrastructure for each scanner, in order to conduct a (configurable) number of retries before declaring the error fatal.

```
select from documents where status = error and scanner = ?
```
This query will want to filter on scanner and status.

### 3 - What side-effects have not yet been completed for Document X?
This question should be asked when a document is restarted. The answer should be cached in the document and used by routers to ensure side-effects are not repeated.

```
select from relationships where status < indexed and doc_id = ? and scanner = ?
```
This query will want to filter on scanner, status and doc_id

### 4 - Has this scanner ever seen the current version of document X before?
This is a key question for both fault tolerance and incremental indexing. Fault tolerant indexing needs to answer this question when re-feeding a document that was incompletely processed. If the document changed since the last attempt all previous side effect emissions may be invalid. Detecting changes in the hash of document bytes also is used as a default incremental indexing strategy.

```
select from documents where docid = ? and hash = ? and scanner = ?
```

This query filters on id, hash and scanner.

## Tables

```
CREATE TABLE IF NOT EXISTS jesterj.fault_tolerant(
          docid     text,
          logger    text,
          tstamp    timestamp,
          scanner   text,
          status    int,
          message   text,
          md5hash   text,
          PRIMARY   KEY (docid, scanner));
CREATE INDEX ft_by_status ON jesterj.fault_tolerant( status ) 
```