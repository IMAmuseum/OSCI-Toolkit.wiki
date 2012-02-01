The online version of ePub content for a publication will be fetched via URL with the format http://[hostname]/[book title]. This URL will return the [ePub Package Document](http://idpf.org/epub/30/spec/epub30-publications.html#sec-package-def), which contains publication metadata and references to all content contained in the publication. There will also be a URL for the downloadable version of the publication, which will return all of the ePub resources in a zip container with the .epub extension.


Example:
```xml
    <package version="3.0" unique-identifier="publication-id">
      <metadata xmlns:dc="http://purl.org/dc/elements/1.1/">
        <dc:identifier id="publication-id">urn:uuid:A1B0D67E-2E81-4DF5-9E67-A64CBE366809</dc:identifier>
        <dc:title>Publication Title</dc:title>
        <dc:language>en</dc:language>
        <meta property="dcterms:modified">2011-01-01T12:00:00Z</meta>
        ... (additional metadata)
      </metadata>
      <manifest>
        <item id="nav" href="http://hostname/navigation/toc/book1" properties="nav" media-type="application/xhtml+xml"/>
        <item id="section1" href="http://hostname/book1/section1" media-type="application/xhtml+xml"/>
        <item id="section2" href="http://hostname/book1/section2" media-type="application/xhtml+xml"/>
        ... (additional resources)
      </manifest>
      <spine>
        <itemref idref="section1"/>
        <itemref idref="section2"/>
        ... (additional items in the primary sequence of content)
      </spine>
    </package>
```
Note: A conforming ePub reader must recognize the manifest item with properties="nav" as the Navigation Document for the publication

Note: There is also an optional [\<bindings\>](http://idpf.org/epub/30/spec/epub30-publications.html#elemdef-bindings) element of \<package\> which we may use to handle advanced media types.

Note: When exporting the ePub content as a file, the URLs within the manifest should be converted to relative file paths corresponding to the files that will be exported into the ePub container (i.e. zip archive).

### Under the hood

Drupal endpoints: 

* /node/#/package.opf. This will return the package document for the book that contains the node.
* /node/#/download.epub. This will return all resources for the book containing the node, packaged in a zip container.
