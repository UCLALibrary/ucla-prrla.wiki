## Solr version  4.10


### Resources

 [Solr 4.10 Reference guide](https://archive.apache.org/dist/lucene/solr/ref-guide/apache-solr-ref-guide-4.10.pdf)

 [Solr 4.10 tutorial](https://lucene.apache.org/solr/4_10_0/tutorial.html)

 [Solr Query Syntax](https://wiki.apache.org/solr/SolrQuerySyntax)



### Search URL
Test url to return results for search result page with data for the left facet fields : http://test-solr.library.ucla.edu/solr/prrla/select?q=*%3A*&wt=json&indent=true&facet=true&facet.field=institutionName&facet.field=collectionName&facet.field=type_keyword&facet.field=creator_keyword&facet.field=decade

#### Search

http://test-solr.library.ucla.edu/solr/prrla/select?q=love&wt=json&indent=true

#### Browse


[Institutions](http://test-solr.library.ucla.edu/solr/prrla/select?q=*%3A*&rows=0&wt=json&indent=true&facet=true&facet.field=institutionName)

[Collections](http:/test-solr.library.ucla.edu/solr/prrla/select?q=*%3A*&rows=0&wt=json&indent=true&facet=true&facet.field=collectionName)

[Types](http:/test-solr.library.ucla.edu/solr/prrla/select?q=*%3A*&rows=0&wt=json&indent=true&facet=true&facet.field=type_keyword)

[Authors](http://test-solr.library.ucla.edu/solr/prrla/select?q=*%3A*&rows=0&wt=json&indent=true&facet=true&facet.field=creator_keyword)

[Decade](http://test-solr.library.ucla.edu/solr/prrla/select?q=*%3A*&rows=0&wt=json&indent=true&facet=true&facet.field=decade)



### View Item Record

http://test-solr.library.ucla.edu/solr/prrla/select?q=id%3Aoai_3Alibrary.ucla.edu_3Asheetmusic_2FSX102871.xml&wt=json&indent=true
