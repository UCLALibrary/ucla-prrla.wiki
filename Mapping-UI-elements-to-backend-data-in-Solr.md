h1. *Solr version: 4.10*

*Test  search/index url: [http://test-solr.library.ucla.edu/solr/prrla/select?q=*%3A*&wt=json&indent=true]*

*\\
*

*\\
*

*\\
*

*Search Results and Item View :*

\\


* DC Elements can be 0 to unbounded
* {color:#FF0000}*  {color}Required for PRRLA project 

||Dublin Core elements||example||solr document||UI elements||
|{color:#1A1AA6}title{color:#FF0000}*{color}{color}|\\

{code}<dc:title>And that ain't all</dc:title>
    
<dc:title>There are times, there are times, when I feel so glad [first line]</dc:title>
    
<dc:title>She's got a pair of lips that ask for lovin' [first line of chorus]</dc:title>
{code}
\\

|title_keyword|Title (indexed)|
|{color:#1A1AA6}creator{color:#FF0000}*{color}{color}|\\

{code} <dc:creator>Stept, Sammy [composer]</dc:creator>
    
 <dc:creator>Green, Bud [lyricist]</dc:creator>
{code}
\\

|creator_keyword|Author\\ \\
(indexed)|
|{color:#1A1AA6}subject{color}|\\

{code}<dc:subject>Portraits</dc:subject>
{code}
\\

|subject_keyword|Subject|
|{color:#1A1AA6}description{color}|\\

{code}<dc:description>Portrait of Sophie Tucker (?) on cover. Portrait of Wellington Cross on cover. </dc:description>
    
<dc:description>Moderato [tempo]</dc:description>
    
<dc:description>E flat Major [key]</dc:description>
{code}
\\

|description_keyword|Description|
|{color:#1A1AA6}publisher{color}|\\

{code} <dc:publisher>New York : Al. Piantadosi &amp; Co.</dc:publisher>
{code}
\\

|publisher_keyword|Publisher|
|{color:#1A1AA6}contributor{color}|\\
|contributor_keyword|Contributor|
|{color:#1A1AA6}date{color:#FF0000}*{color}{color}|will be normalized to convert year format
{code}<dc:date>1998-02-16</dc:date>


{code}

\\

|date_keyword|Date (year format)\\ \\
(indexed)|
|{color:#1A1AA6}type{color}|\\
|type_keyword|_{color:#008080}Type{color}_|
|{color:#1A1AA6}format{color}|\\
|format_keyword|{color:#008080}_Format_{color}|
|{color:#1A1AA6}identifier{color}|\\

{code}<dc:identifier>http://digital.library.ucla.edu/apam/librarian?ITEMID=ACAND</dc:identifier>
    
   <dc:identifier>http://digital.library.ucla.edu/apam/librarian?ITEMID=ACAND</dc:identifier>
{code}
\\

|identifier_keyword|Identifier\\ \\
External Links\\ \\
View Item at link|
|{color:#1A1AA6}source{color}|\\

{code}<dc:source>SX157106, NS BOX 7</dc:source>
{code}
\\

|source_keyword|Source|
|{color:#1A1AA6}language{color}|\\

{code}<dc:language>English</dc:language>
{code}
\\

|language_keyword|Language|
|{color:#1A1AA6}relation{color}|\\
|relation_keyword|{color:#008080}_Relation_{color}|
|{color:#1A1AA6}coverage{color}|\\
|coverage_keyword|_{color:#008080}Coverage{color}_|
|{color:#1A1AA6}rights{color}|\\

{code}<dc:rights>UCLA Library</dc:rights>
{code}
\\

|rights_keyword|Rights|
|\\
|\\
|institutionKey\\ \\
institutionName|Institution\\ \\
(indexed)|
|\\
|\\
|collectionKey\\ \\
collectionName|Collection\\ \\
(indexed)|

\\


{color:#008080}All the dublin core elements will be available in full Item Record view.{color}

{color:#008080}\\
{color}

\\


*Facets:*

||dc element||notes||solr field||UI||
|\\
|set name in the OAI Request. not sure how to map for resourcesync records|collections|Collection|
|\\
|Prrla member institution|institutions|Institution|
|dc.creator|\\
|authors|Authors|
|dc.type|\\
|types|Item Type|
|dc.date\\ \\
\\
|normalized dates first and then do the decade extraction in Solr , look at sheetmusic solr schema.xml|decade|decade|

\\


\\


*Missing UI Elements in DC*

# *Collection{color:#FF0000}*{color}*
# *Institution{color:#FF0000}*{color}*
# *Alternate Title*
# *Alternative Title*
# *Abstract*
# *First Line*
# *Decade facet*

*Other Solr fields*

* *id*
* *thumbnailExists (its a true or false flag)*
* *fileName*\\
\\


*\\
*

{color:#003366}_*Thumbnails will be harvested, if member institution provide repository url.*_{color}
{color:#003366}_*\\
*_{color}