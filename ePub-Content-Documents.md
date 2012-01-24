
An ePub publication must supply at least one [Content Document](http://idpf.org/epub/30/spec/epub30-contentdocs.html#sec-xhtml). These documents are referred to by both the Package Document and the Navigation Document.

OSCI Toolkit will provide the Content Document for a section at http://[hostname]/[book name]/[section name]. The following sections highlight how OSCI Toolkit features will be represented within the ePub specification:

## Footnotes:

Footnotes can use the **noteref** type from the default epub:type vocabulary.

    <html … xmlns:epub="http://www.idpf.org/2007/ops">
        …
        <p> … <a epub:type="noteref" href="#n1">1</a> … </p>    
        …
        <aside epub:type="footnote" id="n1">
            …    
        </aside>
        …
    </html> 

## User notes:

We should be able to use the same method as footnotes, but with a custom value of **osci-tk-user-note** for the epub:type attribute. These could then be handled in a different manner, and will be ignored by readers that don't recognize our custom type.