An ePub publication must supply at least one [Content Document](http://idpf.org/epub/30/spec/epub30-contentdocs.html#sec-xhtml). These documents are referred to by both the Package Document and the Navigation Document.

OSCI Toolkit will provide the Content Document for a section at http://[hostname]/[book name]/[section name]. The following sections highlight how OSCI Toolkit features will be represented within the ePub specification:

## Paragraphs:

Paragraphs should be identified with an id such as **paragraph-N**, allowing them to be referenced with a URL of the form http://url-to-the-section/#paragraph-N. 

## Figures:

A figure reference will be identified with an id of the form **figref-book#-section#-N**. The corresponding figure parameters will be defined in a document referred to by the manifest. The contents within the object tag will be rendered if the media type is not supported by the reader and the reader is unable to execute the script for the media type referenced in the bindings.
```html
    <object id='figref-3-13-4' type='application/osci-tk-conservation-figure' data='figure-2.xml'>
      <div class='figure-reference'>
        <img src="url-to-fallback-image"/>
        <div class='caption'>Fig. 13.4</div>
      </div>
    </object>
```
The relevant parts of the package document would look like this:
```xml
    <manifest>
        ...
        <item id='figimg-2' href="url-to-fallback-image" 
            media-type="image/jpeg"
        <item id="figure-2" href="figure-2.xml" 
            media-type="osci-tk-conservation-figure"/>
        ...
    </manifest>
```
The corresponding XML may look like:
```html
    <figure id="osci_body_fig_45_12" data-position="tl" data-columns="30%" data-aspect="1.6901" data-vertical_position="t" data-horizontal_position="l" data-figure_type="image" data-options="{}" data-occurences="1"  class="image">
    <a name="osci_body_fig_45_12"></a>
    <div class="figureContent">
        <a href="http://stanley.imamuseum.org/osci/sites/default/files/images/4_Monet%2C%2BLa%2BPointe%2Bde%2Bla%2BH%C3%A8ve%2Bat%2BLow%2BTide%2C%2B1865%2C%2BKimbell%2BArt%2BMuseum.jpg" title="Fig. 13.4
	Pointe de la Hève at Low Tide (Kimbell Art Museum)"><img class="osci_image_full" data-src="http://stanley.imamuseum.org/osci/sites/default/files/images/4_Monet%2C%2BLa%2BPointe%2Bde%2Bla%2BH%C3%A8ve%2Bat%2BLow%2BTide%2C%2B1865%2C%2BKimbell%2BArt%2BMuseum.jpg" alt="Fig. 13.4
	Pointe de la Hève at Low Tide (Kimbell Art Museum)" title="Fig. 13.4
	Pointe de la Hève at Low Tide (Kimbell Art Museum)" /> <img class="osci_image_256" typeof="foaf:Image" data-src="http://stanley.imamuseum.org/osci/sites/default/files/styles/osci_image_256/public/images/4_Monet%2C%2BLa%2BPointe%2Bde%2Bla%2BH%C3%A8ve%2Bat%2BLow%2BTide%2C%2B1865%2C%2BKimbell%2BArt%2BMuseum.jpg" alt="Fig. 13.4
	Pointe de la Hève at Low Tide (Kimbell Art Museum)" title="Fig. 13.4
	Pointe de la Hève at Low Tide (Kimbell Art Museum)" /> <img class="osci_image_512" typeof="foaf:Image" data-src="http://stanley.imamuseum.org/osci/sites/default/files/styles/osci_image_512/public/images/4_Monet%2C%2BLa%2BPointe%2Bde%2Bla%2BH%C3%A8ve%2Bat%2BLow%2BTide%2C%2B1865%2C%2BKimbell%2BArt%2BMuseum.jpg" alt="Fig. 13.4
	Pointe de la Hève at Low Tide (Kimbell Art Museum)" title="Fig. 13.4
	Pointe de la Hève at Low Tide (Kimbell Art Museum)" /> <img class="osci_image_1024" typeof="foaf:Image" data-src="http://stanley.imamuseum.org/osci/sites/default/files/styles/osci_image_1024/public/images/4_Monet%2C%2BLa%2BPointe%2Bde%2Bla%2BH%C3%A8ve%2Bat%2BLow%2BTide%2C%2B1865%2C%2BKimbell%2BArt%2BMuseum.jpg" alt="Fig. 13.4
	Pointe de la Hève at Low Tide (Kimbell Art Museum)" title="Fig. 13.4
	Pointe de la Hève at Low Tide (Kimbell Art Museum)" /></a>    </div>
        <div class="figureThumbnail" data-figure_id="osci_body_fig_45_12" data-pager_display="13.4">
        <img data-figure_id="osci_body_fig_45_12" data-figure_number="4" data-occurences="1" typeof="foaf:Image" src="http://stanley.imamuseum.org/osci/sites/default/files/styles/osci_thumbnail_165w/public/images/4_Monet%2C%2BLa%2BPointe%2Bde%2Bla%2BH%C3%A8ve%2Bat%2BLow%2BTide%2C%2B1865%2C%2BKimbell%2BArt%2BMuseum.jpg" alt="13_4" />        <span class="figure_number">Fig. 13.4</span>
    </div>
        <figcaption class="osci_body_fig_45_12">
        <span class="figure_number">Fig. 13.4</span>
        <p>
	<em>Pointe de la Hève at Low Tide</em> (Kimbell Art Museum)</p>    </figcaption>
    </figure>
```

In our case, our reader will support the osci-tk-conservation-figure type. It will see this type on the object element for the figure reference and load the data from the data attribute. If we decide to provide support for our custom media type in other ePub readers, we will need to add a script and a bindings section to the package document like so:
```xml
    <manifest>
        ...
        <item id='figimg-2' href="url-to-fallback-image" 
            media-type="image/jpeg"
        <item id="figure-2" href="figure-2.xml" 
            media-type="osci-tk-conservation-figure"/>
        <item id="osci-tk-conservation-figure-viewer" href="impl.xhtml" 
            media-type="application/xhtml+xml" 
            properties="scripted"/>
        ...
    </manifest>
    <bindings>
      <mediaType handler="osci-tk-conservation-figure-viewer" media-type="application/osci-tk-conservation-figure"/>
    </bindings>
```
The reader will check the bindings in the package document, see that the osci-tk-conservation-figure-viewer item in the manifest handles this media type, and use it to process the data (we'll need to look into this more if we want to provide this feature). If the script cannot be executed or a handler can't be found (as would be the case if we don't implement the binding), the fallback content in the object element will be displayed. The best practice would be to use a file referenced in the manifest for the figure data so that a binding could be implemented in the future.

## Footnotes:

Footnotes can use the **noteref** type from the default epub:type vocabulary.
```html
    <html … xmlns:epub="http://www.idpf.org/2007/ops">
        …
        <p> … <a epub:type="noteref" href="#n1">1</a> … </p>    
        …
        <aside epub:type="footnote" id="n1">
            …    
        </aside>
        …
    </html> 
```
## User notes:

We should be able to use the same method as footnotes, but with a custom value of **osci-tk-user-note** for the epub:type attribute. These could then be handled in a different manner, and will be ignored by readers that don't recognize our custom type.