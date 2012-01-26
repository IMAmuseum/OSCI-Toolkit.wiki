The search api provides an interface for searching across the contents of publications. All search results are returned at a paragraph level, this will provide the user interface with the ability to locate the specific results in the scope of the larger book. The api will leverage Apache Solr (http://lucene.apache.org/solr/) to provide the search capabilities and will therefore conform to the standard Solr interface.

## Indexing Content

All book content should be indexed at the paragraph level. This will allow the content to be returned at a granularity that is useful to the user. In addition to indexing paragraph content, footnotes and figure captions can also be added to the index. The following fields are required to meet the Solr Search specification:

* id - a unique id (a combination of book_id-section_id-content_id)
* book_id - the id of the book the paragraph belongs to
* section_id - the id of the section the paragraph is a part of
* content_id - the id of the paragraph/footnote/caption
* content - the content of the paragraph
* url - the url that would link a user to the specific piece of content
* type - paragraph||footnote||figure

## Searching Content

The following parameters are available for searching content:

* q - The user entered query string
* start - The start offset for paginated results
* rows - The number of results to return
* fq - Filter query to restrict docs to search (see http://wiki.apache.org/solr/CommonQueryParameters#fq)
* sort - What field and direction to sort the results on (default is by relevancy)

## Results

The search results will conform to the following structure:

```javascript
{
    response : {
        numFound : 1,
        start : 0,
        maxScore : 1.591823,
        docs : [
            {
                id : "book-1-section-1-paragraph-1",
                book_id : "book-1",
                section_id : "section-1",
                content_id : "paragraph-1",
                content : "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce...",
                url : "http://.com/book-1/webreader/section-1#paragraph-1",
                type : "paragraph",
                score : 1.591823
            }
        ]
    }
}
```