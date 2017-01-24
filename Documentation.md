# Prerequisites
* Java 8 only
* Only tested on *nix platforms YMMV elsewhere

# Getting Started

## Directory structure
The present directory structure in the repository was created long ago, and was very forward looking. Presently the only area of any interest is in /code/injest. An example is _under construction_ in /code/examples **Everything else should be ignored for now.**

## Running
At this early stage, things are still a bit rough. If you see something that isn't the greatest, certainly tell us about it in an issue here on github. Although the current release is 0.1, this is no longer recommended. Many issues have been fixed and building a 0.2-SNAPSHOT version from source is presently the way to go.

1. Clone the source repository
1. in /injest run ./gradlew install to make JesterJ available in your local maven repo.
1. in your project create a java class that implements PlanProvider and is annotated with @JavaPlanConfig
1. in your project produce a jar file that contains your implementation of PlanProvider (myPlan.jar)
1. In /injest run `./gradlew oneJar`
1. in /injest/build/libs run `java -jar -Djj.javaConfig=myPlan.jar ingest-node.jar NODENAME NODEPASS`

NODENAME and NODEPASS are not actually in use, in the future they will serve as a means for identifying instances (nodes) and controlling access to the cooperating set of nodes. But that's all still in the works. For now I just use "foo" and "bar". 

The convenient thing about this is you can also include your custom processors or scanners (see below) in the myPlan.jar. JesterJ will scan the jar and execute the plan from the first annotated class. This may sound restrictive, but it's worth remembering that plans are Directed Acyclic graphs and need not be fully connected, so any number of pipelines can be included in one plan. Also since it's java you are free to create other cooperating classes that contribute portions of the config if one java class seems to be getting unwieldy.

## Writing Custom Processors

This should be easy. If it's not please write me an issue here in github! All you need to do is implement org.jesterj.ingest.model.DocumentProcessor and pass an instance of your processor to `StepImpl.Builder.withProcessor()`. That is the only hard requirement right now, but here are some suggestions for smoother operation and adaptability to future releases:

* If a document errors out it should do `doc.setStatus(Status.ERROR)` and return it from the method. Logging the status change and not sending it to the next step is handled by the framework.
* If a document should be dropped, again `doc.setStatus(Status.DROP)` and return it from `processDocument()`
* Your processor should either be stateless or immutable if possible. There will be lots of threads out there and it's far easier to be immutable than thread safe.
* For future compatibility you will be best served by creating a builder pattern similar to the existing DocumentProcessor implementations, StepImpl, PlanImpl etc. In the next release we will be serializing the and deserializing the builder objects.

## Writing Scanners

A scanner is more complicated. It generally needs to actively poll a system for changes, listen for events, or perhaps both. In the present release we only have one scanner, a SimpleFileWatchScanner that recursively scans a directory and then watches for changes to files in that directory and its descendants. Scanners will be an area of heavy development for the next release so expect to see changes that may require you to adjust your code. That said the following may help future proof your Scanner

* Extend ScannerImpl.java and ScannerImpl.Builder.java (both of which are abstract) 
* Scanners MUST set an id on the document. 
* It is a good idea to use an ID that your scanner could parse to locate and re-feed the document. This is expected to be required for fault tolerance features in 0.2
* Please note the calls to super class in the builder methods such as batchSize() and the use of a getObject getter. You should override this getObject method to ensure that your builder's object is updated.
* 0.2 release may move some of the infrastructure you see in SimpleFileWatchScanner up to the parent class.
* Just as with document processors, scanners will be serialized/deserialized based on their builder class in 0.2 so keep the builder methods accepting simple arguments. For example accept a JDBC connection string, not a JDBC Connection object.

