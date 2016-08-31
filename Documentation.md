# Getting Started

At this early stage, things are still a bit rough. If you see something that isn't the greatest, certainly tell us about it in an issue here on github. In the presently released 0.1, If you want to try it out you will have to essentially write a plan in java and then invoke that plan by adding a line calling your code in Main.java. This makes the jar file in the release directory useless, as you have to check out and build to do that. However, **there is a better option already implemented for 0.2.(see below)**  But for 0.1 here's what you would do:

1. Clone the source repository
1. Write any processors or scanners you need that we don't already have
1. Edit `/ingest/src/main/java/org/jesterj/ingest/Main.java` to create the desired flow
1. In /injest run `./gradlew oneJar`
1. in /injest/build/libs run `java -jar ingest-node.jar NODENAME NODEPASS`

NODENAME and NODEPASS are not actually in use, in the future they will serve as a means for identifying instances (nodes) and controlling access to the cooperating set of nodes. But that's all still in the works. For now I just use "foo" and "bar". 

You will want to take some care in writing any code that accesses filesystem locations. As mentioned above these things should and will be configureable but hey, this is 0.1! 

# Externalizing Config

Starting with 0.2 (and currently available on head) you can now externalize your pipeline configuration into a class that implements org.jesterj.ingest.PlanProvider and annotate that class with @JavaPlanConfig. This then allows you to run ingestion like this:

    java -jar -Djj.javaConfig=myJar.jar ingest-node.jar foo bar

The convenient thing about this is you can also include your custom processors or scanners (see below) in the same jar. JesterJ will scan the jar and execute the plan from the first annotated class. This may sound restrictive, but it's worth remembering that plans are Directed Acyclic graphs and need not be fully connected, so any number of pipelines can be included in one plan. 

# Writing Custom Processors

This should be easy. If it's not please write me an issue here in github! All you need to do is implement org.jesterj.ingest.model.DocumentProcessor and pass an instance of your processor to `StepImpl.Builder.withProcessor()`. That is the only hard requirement right now, but here are some suggestions for smoother operation and adaptability to future releases:

* If a document errors out it should do `doc.setStatus(Status.ERROR)` and return it from the method. Logging the status change and not sending it to the next step is handled by the framework.
* If a document should be dropped, again `doc.setStatus(Status.DROP)` and return it from `processDocument()`
* Your processor should either be stateless or immutable if possible. There will be lots of threads out there and it's far easier to be immutable than thread safe.
* For future compatibility you will be best served by creating a builder pattern similar to the existing DocumentProcessor implementations, StepImpl, PlanImpl etc. In the next release we will be serializing the and deserializing the builder objects.

# Writing Scanners

A scanner is more complicated. It generally needs to actively poll a system for changes, listen for events, or perhaps both. In the present release we only have one scanner, a SimpleFileWatchScanner that recursively scans a directory and then watches for changes to files in that directory and its descendants. Scanners will be an area of heavy development for the next release so expect to see changes that may require you to adjust your code. That said the following may help future proof your Scanner

* Extend ScannerImpl.java and ScannerImpl.Builder.java (both of which are abstract) 
* Scanners MUST set an id on the document. 
* It is a good idea to use an ID that your scanner could parse to locate and re-feed the document. This is expected to be required for fault tolerance features in 0.2
* Please note the calls to super class in the builder methods such as batchSize() and the use of a getObject getter. You should override this getObject method to ensure that your builder's object is updated.
* 0.2 release may move some of the infrastructure you see in SimpleFileWatchScanner up to the parent class.
* Just as with document processors, scanners will be serialized/deserialized based on their builder class in 0.2 so keep the builder methods accepting simple arguments. For example accept a JDBC connection string, not a JDBC Connection object.

