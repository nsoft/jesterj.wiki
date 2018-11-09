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


## Writing a Plan Provider
There are 3 basic things to do in a plan provider. 
1. Configure the steps you will need using fluent/builder apis
2. String your steps together by defining the predecessor(s) of each step using planBuilder.addStep()
3. Call planBuilder.build() and return the result

You can see an example of this here:

[ShakespeareConfig.java](https://github.com/nsoft/jesterj/blob/master/code/examples/shakespeare/src/main/java/org/jesterj/example/shakespeare/ShakespeareConfig.java)

If you run `java -jar jesterj-node-1.0-beta2.jar -z viz.png example-shakespeare-1.0-beta2.jar NODENAME NODEPASS` This produces a png visualization of the plan that looks like this:

![](https://user-images.githubusercontent.com/3340874/41824296-ed4c3eae-77db-11e8-876f-69426007b198.png)
 
## Writing Custom Processors

This should be easy. If it's not please write me an issue here in github! All you need to do is implement org.jesterj.ingest.model.DocumentProcessor and pass an instance of your processor to `StepImpl.Builder.withProcessor()`. That is the only hard requirement right now, but here are some suggestions for smoother operation and adaptability to future releases:

### Guidelines
* If a document errors out it should do `doc.setStatus(Status.ERROR)` and return it from the method. Logging the status change and not sending it to the next step is handled by the framework.
* If a document should be dropped, again `doc.setStatus(Status.DROP)` and return it from `processDocument()`
* Your processor should either be stateless or immutable if possible. There will be lots of threads out there and it's far easier to be immutable than thread safe.
* For future compatibility you will be best served by creating a builder pattern similar to the existing DocumentProcessor implementations, StepImpl, PlanImpl etc. In the next release we will be serializing the and deserializing the builder objects.

### Intellij Templates
A template for creating a document processor implementation is available here

https://github.com/nsoft/jesterj/tree/master/code/ingest/ide-helpers/intellij/create-file-templates

## Writing Scanners

A scanner is more complicated. It generally needs to actively poll a system for changes, listen for events, or perhaps both. In the present release we only have one scanner, a SimpleFileWatchScanner that recursively scans a directory and then watches for changes to files in that directory and its descendants. Scanners will be an area of heavy development for the next release so expect to see changes that may require you to adjust your code. That said the following may help future proof your Scanner

* Extend ScannerImpl.java and ScannerImpl.Builder.java (both of which are abstract) 
* Scanners MUST set an id on the document. 
* It is a good idea to use an ID that your scanner could parse to locate and re-feed the document. This is expected to be required for fault tolerance features in 1.0
* Please note the calls to super class in the builder methods such as batchSize() and the use of a getObject getter. You should override this getObject method to ensure that your builder's object is updated.
* 1.0 release may move some of the infrastructure you see in SimpleFileWatchScanner up to the parent class.
* Just as with document processors, scanners will be serialized/deserialized based on their builder class in 1.0 so keep the builder methods accepting simple arguments. For example accept a JDBC connection string, not a JDBC Connection object.

