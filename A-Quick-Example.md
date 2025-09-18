# Make it Run
For folks who like to "see it go" to get a feel for something new, there is a pre-baked example of processing text documents (the complete works of William Shakespeare). This example is maintained here:

https://github.com/nsoft/jesterj/tree/master/code/examples/shakespeare

If you experience difficulty or errors please report them as issues. 

# Customize It
Of course the example above is a toy example and you will likely look at it and wonder which parts are significant, so here's a link to [an example](https://github.com/nsoft/index-solr-ref-guide) of how to convert the Shakespeare example into your own project. This example does the following:

* [Starts with](https://github.com/nsoft/index-solr-ref-guide/commit/b577242b341a2e13ad49cfedee390daef2a8d89f) the Shakespeare example (Astute observers may notice I accidentally made one minor change before checking that in, but "starting from Shakespeare" is a supported/intentional boostrap methodology for initiating a project of your own)
* Indexes the [Solr Ref Guide instead of Shakespeare's works](https://github.com/nsoft/index-solr-ref-guide/blob/main/src/main/java/org/jesterj/index/refguide/SolrRefguideConfig.java#L45)
* Includes a [custom `DocumentProcessor`](https://github.com/nsoft/index-solr-ref-guide/commit/91218c693b7b914d4d0c8fb730b05de7fd814fdb#diff-7c5bfa42f211513c78f46e96116f2dc4a3e8e53942998bba62641e2c617c4a63R16-R26) that you might want to write for this use case. (The ref guide has a `<nav>` element on every page and searches that hit terms from that `<nav>` element return every page, which is horrible precision from a user perspective)
* Demonstrates the [use of 3rd party libraries](https://github.com/nsoft/index-solr-ref-guide/commit/91218c693b7b914d4d0c8fb730b05de7fd814fdb#diff-49a96e7eea8a94af862798a45174e6ac43eb4f8b4bd40759b5da63ba31ec3ef7R17-R28) (for parsing the ref guide html to find the `<nav>` elements)
* Demonstrates the [three simple steps](https://github.com/nsoft/index-solr-ref-guide/commit/91218c693b7b914d4d0c8fb730b05de7fd814fdb#diff-7605e15a2269ad0ba048bb5f992d763cc1c9ce589081835bf22815fc9b6ac88aR35) for adding a step to a JesterJ ingestion plan.