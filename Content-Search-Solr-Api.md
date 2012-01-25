The search api provides an interface for searching across the contents of publications. All search results are returned at a paragraph level, this will provide the user interface with the ability to locate the specific results in the scope of the larger book. The api will leverage Apache Solr (http://lucene.apache.org/solr/) to provide the search capabilities and will therefore conform to the standard Solr interface.

## Indexing Content

All book content should be indexed at the paragraph level. This will allow the content to be returned at a granularity that is useful to the user. In addition to indexing paragraph content, footnotes and figure captions can also be added to the index. The following fields are required to meet the Solr Search specification:

* book_id - the id of the book the paragraph belongs to
* section_id - the id of the section the paragraph is a part of
* id - the id of the paragraph/footnote/caption
* content - the content of the paragraph
* url - the url that would link a user to the specific piece of content
* type - paragraph||footnote||figure

## Searching Content

The following parameters are available for searching content:

* q - The user entered query string
* 

## Results

The search results will conform to the following structure:

```xml
<response>
    <result name="response" numFound="89" start="0" maxScore="1.5913925">

    </result>
</response>
```