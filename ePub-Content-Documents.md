An ePub publication must supply at least one [Content Document](http://idpf.org/epub/30/spec/epub30-contentdocs.html#sec-xhtml). These documents are referred to by both the Package Document and the Navigation Document.

OSCI Toolkit will provide the Content Document for a section at http://[hostname]/[book name]/[section name]. The following sections highlight how OSCI Toolkit features will be represented within the ePub specification:

## Paragraphs:

Paragraphs should be identified with an id such as **paragraph-N**, allowing them to be referenced with a URL of the form http://url-to-the-section/#paragraph-N. 

## Figures:

Figures should be identified with an id of the form **figure-N**. This will allow them to be referenced using http://url-to-the-section/#figure-N. We can leverage the bindings feature in the Package Document to provide widgets that implement advanced figure features. The markup in the content document would look like this:

    <object id='figure-3' type='application/osci-tk-conservation-figure' data='url-to-the-data'>
      <img src="url-to-fallback-image"/>
    </object>

The relevant parts of the package document would look like this:
  
    <manifest>
        <item id="osci-tk-conservation-figure" href="osci-tk-conservation-figure.xhtml" 
              media-type="application/xhtml+xml" properties="scripted"/>
    </manifest>
    <bindings>
      <mediaType handler="osci-tk-conservation-figure" media-type="application/osci-tk-conservation-figure"/>
    </bindings>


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