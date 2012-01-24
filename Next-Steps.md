## Intermediate format
Need to document the following items.

* Table of contents
* Figure data and options
* Linking to figures, footnotes, and content
* Overall structure (e.g. where do figures go)
* Article/section/... html tag usage
* What things to avoid

## API
A list of the API categories to be implemented. Note that users are excluded from the API.

* Table of contents
    * URI:
        * epub content - http://.com/book1, 
        * pdf - http://.com/pdf/book1, 
        * webreader intialized from http://.com/webreader/book1, 
        * webreader - http://.com/webreader/book1/section1
        * webreader paragraph link - http://.com/webreader/book1/section1#p23

* Content fetch
    * URI's provided by the Table of Contents
        * http://.com/book1/section1
        
* Search
    * Content (para granularity)
    * Captions
    * Footnotes
    * User notes
* Notes
* Citation

## Download/Conversion
Interface for converting the HTML format to PDF, ePUB, mobi, etc.

## Front-end
A list of the front end javascript modules to be abstracted and developed.

* Caching
* Multi-column layout
    * text resize
* Navigation
* Timeline
* Figure handlers
* Citation
* Notes
* Search