The Citation api provides the ability to retrieve a citation for a publication at the paragraph level. The API currently supports both the MLA and Chicago style citations.

## Requesting a Citation

* Parameters
    * book_id - The id of the book being cited
    * section_id - The id of the section being cited
    * paragraph_id - The id of the paragraph being cited

## Citation Response

The response will be returned in JSON with the following format:

```javascript
{
    success: (boolean),
    citation: {
        author : "",
        section_title : "",
        book_title : "",
        publisher : "",
        paragraph : "",
        publication_date : "",
        editor : ""
    }
}
```