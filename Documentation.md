# Getting Started

At this early stage, we don't really have a usable binary yet. If you want to try it out you will have to essentially write a plan in java and then invoke that plan by adding a line calling your code in Main.java. Obviously the first task for the next release is to fix that! But for 0.1 That's where we are. So to index documents with JesterJ here's what you do right now:

1. Clone the source repository
1. Write any processors or scanners you need that we don't already have
1. Edit `/ingest/src/main/java/org/jesterj/ingest/Main.java` to create the desired flow
1. In /injest run `./gradlew oneJar`
1. in /injest/build/libs run `java -jar ingest-node.jar NODENAME NODEPASS`

NODENAME and NODEPASS are not actually in use, in the future they will serve as a means for identifying instances (nodes) and controlling access to the cooperating set of nodes. But that's all still in the works. For now I just use "foo" and "bar". 

You will want to take some care in writing any code that accesses filesystem locations. As mentioned above these things should and will be configureable but hey, this is 0.1! 

# Writing Custom Processors

This should be easy. If it's not please write me an issue here in github! All you need to do is implement org.jesterj.ingest.model.DocumentProcessor and pass an instance of your processor to `StepImpl.Builder.withProcessor()`. That is the only hard requirement right now, but here are some suggestions for smoother operation and adaptability to future releases:

* If a document errors out it should do `doc.setStatus(Status.ERROR)` and return it from the method. Logging the status change and not sending it to the next step is handled by the framework.
* If a document should be dropped, again `doc.setStatus(Status.DROP)` and return it from `processDocument()`
* Your processor should either be stateless or immutable if possible. There will be lots of threads out there and it's far easier to be immutable than thread safe.
* For future compatibility you will be best served by creating a builder pattern similar to the existing DocumentProcessor implementations, StepImpl, PlanImpl etc. In the next release we will be serializing the and deserializing the builder objects.
