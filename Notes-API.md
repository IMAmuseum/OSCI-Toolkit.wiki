The Notes API provides the ability to store and retrieve a user's notes for a publication at the paragraph level.

## Storing Notes 
(HTTP POST http://example.com/notes)

Notes are stored for an individual user at the paragraph level

* Parameters
    * book_id (required) - The id of the book to store for
    * section_id (required) - The id of the section to store for
    * paragraph_id (required) - The id of the paragraph to store for
    * note (required) - The content of the note

## Requesting Notes 
(HTTP GET http://example.com/notes?book_id=1&section_id=2&paragraph_id=3)

Notes are retrieved per section, or by section and (optional) paragraph

* Parameters
    * book_id (optional) - The id of the book to retrieve for
    * section_id (optional) - The id of the section to retrieve for
    * paragraph_id (optional) - The id of the paragraph to retrieve for

The response will be returned in JSON with the following format:

```javascript
{
    success: (boolean)
}
```

## Notes API Response

The response will be returned in JSON with the following format:

```javascript
{
    success: (boolean),
    notes: [
        { book_id: (string), section_id: (string), paragraph: (string), note: (string) },
        { book_id: (string), section_id: (string), paragraph: (string), note: (string) },
        { book_id: (string), section_id: (string), paragraph: (string), note: (string) } 
    ]
}
```