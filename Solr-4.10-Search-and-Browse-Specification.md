## Solr version  4.10

### Resources

 [Solr 4.10 Reference guide](https://archive.apache.org/dist/lucene/solr/ref-guide/apache-solr-ref-guide-4.10.pdf)

 [Solr 4.10 tutorial](https://lucene.apache.org/solr/4_10_0/tutorial.html)

 [Solr Query Syntax](https://wiki.apache.org/solr/SolrQuerySyntax)

***

# Table of contents

> [Search](#search-url)
>
> [Search Results Record Fields](#search-results-record-fields)
>   
> [View Item Record](#view-item-record)
>
> [Member Institution Page details](#member-institution-page-details)
>
> [Sorting](#sorting)
>
> [Thumbnail](#thumbnail)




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


### Search Results Record Fields

Say the user searches for  "Carolina mammy" .

The solr query url will be following

http://test-solr.library.ucla.edu/solr/prrla/select?q=Carolina%20mammy&rows=10&start=0&wt=json

The solr doc for one of the item will look like in json format like the example below

```
 "docs":[  
         {  
            "language_keyword":[  
               "English"
            ],
            "title_keyword":[  
               "Carolina mammy",
               "Mammy, Mammy I'm hurrying home, I'm tired of roaming, tired of being alone [alternative title]",
               "Carolina Mammy, I'm longin' for you, Carolina Mammy, I'm lonesome and blue [alternative title]"
            ],
            "publisher_keyword":[  
               "New York",
               "Leo. Feist, Inc."
            ],
            "institutionKey":"ucla",
            "contributor_keyword":[  
               "University of California, Los Angeles. Library. Performing Arts Special Collections"
            ],
            "identifier_keyword":[  
               "http://digital2.library.ucla.edu/viewItem.do?ark=21198/zz001gvgvd"
            ],
            "decade":[  
               "1920"
            ],
            "date_keyword":[  
               "1922"
            ],
            "description_keyword":[  
               "C Major",
               "Al Jolson's big hit in Bombo",
               "Andante moderato"
            ],
            "collectionName":"Archive of Popular American Music",
            "collectionKey":"apam",
            "id":"oai:library.ucla.edu:digital2/21198-zz001gvgvd",
            "institutionName":"University of California, Los Angeles",
            "rights_keyword":[  
               "pd"
            ],
            "_version_":1579017476154327040
         }
         
]
```

Some of the fields in solr document are either an array or of string type.

Following will define which 7 fields to use to display values for search results fields. All the rest of fields will be omitted from the solr document for this search result listing.



**Title** : Use either value from _first_title_ , or from _title_keyword_ fields, title_keyword may be a string or an array type, if it is a array use the first string from array

**Collection** : Use _collectionName_ field value, this field is of string type.

**Institution** :  Use _institutionName_ field value, this field is also of string type.

**Author** : Use _creator_keyword_ field value, the value in this field can be a array or a string type. use the first string value if its an array.

**Date**: Use _date_keyword_ field value, the value in this field can be a array or a string type. use the first string value if its an array.

**View Item Details**: use _id_ field value for this link, this is of string type in solr document.

**View Item At...**: use _identifier_keyword_ value, this could be a of string type or of array type, in either case, check for "http" url in the value.

_If any of the above fields are missing in solr document , do not display the labels with n/a values._


### View Item Record

This section describes , what fields from the solr document will be shown on the View Details page

Assume, the user clicks on the view details link on the search results page and following solr query is sent to the web server,

http://test-solr.library.ucla.edu/solr/prrla/select?q=id%3Aoai_3Alibrary.ucla.edu_3Asheetmusic_2FSX102871.xml&wt=json&indent=true&fl=*_keyword,collectionName,institutionName

Following is the response for the solr query,

```
"docs":[  
   {  
      "file":"oai_3Alibrary.ucla.edu_3Asheetmusic_2FSX102871.xml",
      "fileSize":"1408",
      "fileLastModified":"Wed May 03 22:35:11 PDT 2017",
      "fileDir":"/opt/xml_content/prrla/dc/ucla/apam",
      "fileAbsolutePath":"/opt/xml_content/prrla/dc/ucla/apam/oai_3Alibrary.ucla.edu_3Asheetmusic_2FSX102871.xml",
      "creator_keyword":[  
         "Bernstein, Elmer [composer]",
         "Sheldon, Ernie. [lyricist]"
      ],
      "source_keyword":[  
         "SX102871"
      ],
      "description_keyword":[  
         "Portraits of Kirk Douglas, Senta Berger, Frank Sinatra, Yul Brynner, and John Wayne on cover. ",
         "Moderately [tempo]",
         "E flat Major [key]"
      ],
      "fileName":"oai_3Alibrary.ucla.edu_3Asheetmusic_2FSX102871.xml",
      "institutionKey":"ucla",
      "rights_keyword":[  
         "UCLA Library"
      ],
      "collectionKey":"apam",
      "collectionName":"Archive of Popular American Music ",
      "publisher_keyword":[  
         "New York : United Artists Music Co. Inc."
      ],
      "institutionName":"University of California Los Angeles",
      "language_keyword":[  
         "English"
      ],
      "subject_keyword":[  
         "Portraits",
         "Middle East"
      ],
      "id":"oai_3Alibrary.ucla.edu_3Asheetmusic_2FSX102871.xml",
      "identifier_keyword":[  
         "http://digital.library.ucla.edu/apam/librarian?ITEMID=SX102871",
         "http://digital.library.ucla.edu/apam/librarian?ITEMID=SX102871"
      ],
      "title_keyword":[  
         "Love me true",
         "Love me true, love sunshine love me rain, love me happy love me pain [first line]"
      ],
      "first_title":"Love me true",
      "_version_":1579081017953615872
   }
]
```

Do not use facets to populate metadata on this page.
Use the values from the solr document given in the response above

All the values from following fields will be displayed if present in the solr document. If the field is of type array all the values will be displayed for it

solr document fields|UI Elements Labels
-----|-----------
|title_keyword|Title
|creator_keyword|Author
|subject_keyword|Subject
|description_keyword|Description
|publisher_keyword|Publisher
|contributor_keyword|Contributor
|date_keyword|Date
|type_keyword|Type
|format_keyword|Format
|identifier_keyword|Identifier,URL
|source_keyword|Source
|language_keyword|Language
|relation_keyword|Relation
|coverage_keyword|Coverage
|rights_keyword|Rights
|institutionName|Institution Name
|collectionName|Collection Name


_If any of the above fields are missing in solr document , do not display the labels with n/a values._


### More examples

1. institutiton name link in the list under Institution facet column on the left side of the page on the search results page or for individual members on the Institutions Page
   
    [University of Auckland](http://test-solr.library.ucla.edu/solr/prrla/select?q=*:*&fq=institutionName:%22University%20of%20Auckland%22&wt=json&indent=true&facet=true&facet.field=collectionName&facet.field=institutionName&facet.field=decade&facet.field=type_keyword&facet.field=creator_keyword&facet.mincount=1&facet.limit=-1&facet.sort=count)

2.  Collection Name link in list under the Collections facet on Search Results page  or for individual titles under the collections page

     [History of the University of Auckland](http://test-solr.library.ucla.edu/solr/prrla/select?q=*:*&fq=collectionName:%22History%20of%20the%20University%20of%20Auckland%22&rows=0&wt=json&indent=true&facet=true&facet.field=collectionName&facet.field=institutionName&facet.field=decade&facet.field=type_keyword&facet.field=creator_keyword&facet.mincount=1&facet.limit=-1&facet.sort=count)


3. Author link under  facet Authors

    [Smith, Harry B. [lyricist]](http://test-solr.library.ucla.edu/solr/prrla/select?q=*%3A*&fq=creator_keyword:%22Smith,%20Harry%20B.%20[lyricist]%22&wt=json&indent=true&facet=true&facet.field=creator_keyword&facet.field=institutionName&facet.field=collectionName&facet.field=decade&facet.field=type_keyword&facet.sort=count&facet.mincount=1&facet.limit=-1)

### Member Institution Page details

New fields added to solr for corresponding columns in https://docs.google.com/spreadsheets/d/1cAxYjP10QGlcVPkhvT8SiKZcZ0dmjH056jb-rVUHswc/edit#gid=0

* prrla_member_title
* prrla_member_description
* prrla_member_location 
* prrla_member_email
* prrla_member_phone
* prrla_member_website
* prrla_member_latitude
* prrla_member_longitude

This is how it looks in solr :

http://test-solr.library.ucla.edu/solr/prrla/select?q=prrla_member_title:*&wt=json&indent=true

For institutions list:


you can get the list from the facet filed prrla_member_title

http://test-solr.library.ucla.edu/solr/prrla/select?q=prrla_member_title:*&rows=0&wt=json&indent=true&facet=true&facet.field=prrla_member_title

or from the docs field

http://test-solr.library.ucla.edu/solr/prrla/select?q=prrla_member_title:*&fl=prrla_member_title&rows=40&wt=json&indent=true

Once the user is on individual Member Institution page
The member details can be pulled with following query

http://test-solr.library.ucla.edu/solr/prrla/select?q=prrla_member_title:%22University%20of%20California%20Los%20Angeles%22&wt=json&indent=true
     
To get the collection Names for the page that displays above info, simply use following query:

http://test-solr.library.ucla.edu/solr/prrla/select?q=institutionName:%22University%20of%20California%20Los%20Angeles%22&rows=-1&facet=true&facet.field=collectionName&facet.sort=count&facet.mincount=1&facet.limit=-1

### Sorting

Relevancy 

By default solr returns results sorted by relevancy

title

"&sort=first_title asc" for ascending
"&sort=first_title desc" for descending

date
"&sort=sort_decade asc" for ascending
"&sort=sort_decade desc" for descending


### Thumbnail

To display the thumbnails, use following solr field

thumbnail_url

if the "thumbnail_url" exists in the solr document, use the url (this is url to images on a web server) in this field for thumbnail display.


if "thumbnail_url" does not exists in the solr document , use the default image that Rosalie Lack will provide which will be located with the other images for the site.







    
    