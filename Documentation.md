# Prerequisites
* Java 8 only (JDK 11 is next version that will be supported)
* Only tested on *nix platforms YMMV elsewhere

# Getting Started

## Directory structure
The present directory structure in the repository was created long ago, and was very forward looking. Presently the only area of any interest is in /code/ingest. An example is available in /code/examples/shakespeare **Everything else should be ignored for now.**

## Running

1. import jesterj classes into your java project (i.e. `compile ('org.jesterj:jesterj-ingest:1.0-beta2')` for gradle)
1. In your project create a java class that implements PlanProvider 
1. Annotate your PlanProvider class with @JavaPlanConfig
1. In your project produce a jar file that contains your PlanProvider (myPlan.jar)
1. Download the "node" jar [for our latest release](https://github.com/nsoft/jesterj/releases/download/1.0-beta2/jesterj-node-1.0-beta2.jar)
1. Run:  `java -jar jesterj-node-1.0-beta2.jar myPlan.jar NODENAME NODEPASS`

NODENAME and NODEPASS are not actually in use, in the future they will serve as a means for identifying instances (nodes) and controlling access to the cooperating set of nodes. But that's all still in the works. For now I just use "foo" and "bar". 

The convenient thing about this is you can also include your custom processors or scanners (see below) in the myPlan.jar. JesterJ will scan the jar and execute the plan from the first annotated class. This may sound restrictive, but it's worth remembering that plans are Directed Acyclic graphs and need not be fully connected, so any number of pipelines can be included in one plan. Also since it's java you are free to create other cooperating classes that contribute portions of the config if one java class seems to be getting unwieldy.

## Dependencies
In the event that you need to add dependencies to support your plan's classes they need to be added to the JesterJ node jar file. For example if you use JDBC scanner you need to add a driver jar like this

    $ mkdir lib
    $ cp /Users/gus/.gradle/<blah blah>/postgresql-42.2.5.jar lib
    $ jar uf jesterj-node-1.0-beta2.jar lib/postgresql-42.2.5.jar 





## Writing Scanners

A scanner is more complicated. It generally needs to actively poll a system for changes, listen for events, or perhaps both. Scanners will be an area of heavy development for the next release so expect to see changes that may require you to adjust your code. That said the following may help future proof your Scanner

* Extend ScannerImpl.java and ScannerImpl.Builder.java (both of which are abstract) 
* Scanners MUST set an id on the document. 
* It is a good idea to use an ID that your scanner could parse to locate and re-feed the document. This is expected to be required for fault tolerance features in 1.0
* Please note the calls to super class in the builder methods such as batchSize() and the use of a getObject getter. You should override this getObject method to ensure that your builder's object is updated.
* 1.0 release may move some of the infrastructure you see in SimpleFileWatchScanner up to the parent class.
* Just as with document processors, scanners will be serialized/deserialized based on their builder class in 1.0 so keep the builder methods accepting simple arguments. For example accept a JDBC connection string, not a JDBC Connection object.

