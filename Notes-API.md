The Notes API provides the ability to store and retrieve a user's notes for a publication at the paragraph level.

## Storing Notes 
(HTTP POST http://example.com/api/notes)

Notes are stored for an individual user at the paragraph level

* Parameters
    * id (optional) - The id of the note.  If present, will make update an existing note
    * section_id (required, integer) - The id of the section to store for
    * content_id (required, string) - The id of the paragraph to store for
    * note (required, string) - The content of the note
    * tags (optional, array) - An array of tags to associate with this note

The response will be returned in JSON with the following format:

```javascript
{
    success: (boolean)
    // if success:
    note: {
        id: (int),
        section_id: (int),
        content_id: (string),
        note: (string),
        tags: [(string)]
}
```

## Requesting Notes 
(HTTP GET http://example.com/api/notes?book_id=1&section_id=2&paragraph_id=3)

Notes are retrieved per section, or by section and (optional) paragraph

* Parameters
    * section_id (required) - The id of the section to retrieve for
    * content_id (optional) - The id of the content to retrieve for
    * include_children (optional) - Retrieves notes for all children sections as well

The response will be returned in JSON with the following format:

```javascript
{
    success: (boolean),
    notes: [
        { id: (int), section_id: (int), content_id: (string), note: (string), tags: [(string)] },
        { id: (int), section_id: (int), content_id: (string), note: (string), tags: [(string)] },
        { id: (int), section_id: (int), content_id: (string), note: (string), tags: [(string)] } 
    ]
}
```