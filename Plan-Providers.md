The primary means of configuring JesterJ is by building up a document processing plan. This plan is represented as a 
very simple Java class, designed to have one method and this method is normally organized into 4 parts

# Writing a Plan Provider
There are 3 basic things to do in a plan provider. 
1. Configure the steps you will need using fluent/builder apis
2. String your steps together by defining the predecessor(s) of each step using planBuilder.addStep()
3. Call planBuilder.build() and return the result

You can see an example of this here:

[ShakespeareConfig.java](https://github.com/nsoft/jesterj/blob/master/code/examples/shakespeare/src/main/java/org/jesterj/example/shakespeare/ShakespeareConfig.java)

Notice that the key method is organized as follows:

1. Step builder instantiations
1. Step builder configuration
1. Addition of steps to the plan with specification of predecessor steps

This organization is recommended, but not required. The organization of this method may be varied in any fashion that is valid java syntax.

# Visualization 
If you run `java -jar jesterj-node-1.0-beta2.jar -z viz.png example-shakespeare-1.0-beta2.jar NODENAME NODEPASS` This produces a png visualization of the plan that looks like this:

![](https://user-images.githubusercontent.com/3340874/41824296-ed4c3eae-77db-11e8-876f-69426007b198.png)
 
# Troubleshooting
When a document fails in the pipeline, the message/stack trace may not be easily found and in a large ingest the logs might even have rolled over. Jesterj keeps a record of each document it processed and the final status. Documents that ended with an error and the step on which they failed can be identified by querying the internal Cassandra datastore like this:
```
$ bin/cqlsh --cqlshrc ~/.cassandra/cqlsh/cqlshrc -u cassandra -p cassandra
Connected to jjCassandra at ::1:9042.
[cqlsh 5.0.1 | Cassandra 4.0-alpha3-SNAPSHOT | CQL spec 3.4.5 | Native protocol v4]
Use HELP for help.

cassandra@cqlsh> use jj_logging;
cassandra@cqlsh:jj_logging> select docid, status, message from fault_tolerant where status = 'ERROR';

 status | message
--------+-------------------------------------------------------------------------------------------------------------------------------------------------
  ERROR |   Document processing for file:///mnt/data1/jesterj/customer/pubmed/Micromachines_(Basel)/PMC6187297.nxml terminated (ERROR) after StaxExtract
  ERROR |   Document processing for file:///mnt/data1/jesterj/customer/pubmed/Micromachines_(Basel)/PMC6190194.nxml terminated (ERROR) after StaxExtract
  ERROR | Document processing for file:///mnt/data1/jesterj/customer/pubmed/Micromachines_(Basel)/PMC6187357.nxml terminated (ERROR) after StaxExtract_2
  ERROR | Document processing for file:///mnt/data1/jesterj/customer/pubmed/Micromachines_(Basel)/PMC6187346.nxml terminated (ERROR) after StaxExtract_2
  ERROR |       Document processing for file:///mnt/data1/jesterj/customer/pubmed/Malar_Res_Treat/PMC4811621.nxml terminated (ERROR) after StaxExtract_2
  ERROR |   Document processing for file:///mnt/data1/jesterj/customer/pubmed/Micromachines_(Basel)/PMC6187309.nxml terminated (ERROR) after StaxExtract
  ERROR |   Document processing for file:///mnt/data1/jesterj/customer/pubmed/Micromachines_(Basel)/PMC6316489.nxml terminated (ERROR) after StaxExtract

```