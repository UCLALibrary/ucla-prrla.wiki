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
subject|`<dc:subject>Portraits</dc:subject>`|subject_keyword|Subject
description|`<dc:description>Moderato [tempo]</dc:description>`|description_keyword|Description
publisher|`<dc:publisher>The University of Auckland</dc:publisher>`|publisher_keyword|Publisher
contributor|`Bay, Jacquie (Host / Speaker)`|contributor_keyword|Contributor
date*|`<dc:date>1913</dc:date>`|date_keyword|Date
type|`<dc:type>StillImage</dc:type>`|type_keyword|Type
format|`image/tif`|format_keyword|Format
identifier|`<dc:identifier>http://ark.cdlib.org/ark:/13030/hb00000792</dc:identifier><dc:identifier>8020-1-a.jp2</dc:identifier>`|identifier_keyword|Identifier,URL
source|`<dc:source>Magazine</dc:source>`|source_keyword|Source
language|`<dc:language>English</dc:language>`|language_keyword|Language
relation|`<dc:relation>Events</dc:relation>`|relation_keyword|Relation
coverage|`<dc:coverage>Vancouver (B.C.)</dc:coverage>`|coverage_keyword|Coverage
rights|`<dc:rights>Material in public domain. No restrictions on use.</dc:rights>`|rights_keyword|Rights
n/a|n/a|institutionName|Institution Name
n/a|n/a|collectionName|Collection Name

***

All the Dublin core elements will be displayed on the View Item Record Page

***

### Facets / Browse

Dublin Core elements|notes|solr document fields|UI Elements
--------|-----|-----|-----------
n/a|OAI-PMH Set name|collectionName|Collections
n/a|PRRLA member institution|institutionName|Institutions
dc.creator| Need to verify with the metadata advisers|creator_keyword|Authors
dc.type|Need to verify with the metadata advisers|type_keyword|Types
dc.date|normalized dates to decades in Solr|decade|Decade

Missing UI Elements in DC
* Collection*
* Institution*
* Alternate Title
* Alternative Title
* Abstract
* First Line
* Decade facet
* Other Solr fields
* id
* thumbnailExists (its a true or false flag)
* fileName


Thumbnails will be harvested, if member institution provide repository url.

