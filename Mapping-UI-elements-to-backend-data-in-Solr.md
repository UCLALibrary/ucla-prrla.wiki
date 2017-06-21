This document describes what backend data will be displayed on the UI . For PRRLA ,we are using Dublin core (DC) xml records as our data , these files are indexed in Solr 4.10.

The Test url to query prrla data is 
[Prrla Test Solr Server url]( http://test-solr.library.ucla.edu/solr/prrla/select?q=*%3A*&wt=json&indent=true)

### Search Results and Item View Details:
* DC elements can be 0 to unbounded.
* Required elements will be highlighted in bold 

Dublin Core elements|sample metadata|solr document fields|UI Elements
--------|-----|-----|-----------
title*|`<dc:title>And that ain't all</dc:title><dc:title>There are times, there are times, when I feel so glad [first line</dc:title><dc:title>She's got a pair of lips that ask for lovin' [first line of chorus]</dc:title>`|title_keyword|Title
creator*|`<dc:creator>Stept, Sammy [composer]</dc:creator><dc:creator>Green, Bud [lyricist]</dc:creator>`|creator_keyword|Author

