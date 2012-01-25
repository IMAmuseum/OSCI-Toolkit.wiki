The search api provides an interface for searching across the contents of publications. All search results are returned at a paragraph level, this will provide the user interface with the ability to locate the specific results in the scope of the larger book.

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