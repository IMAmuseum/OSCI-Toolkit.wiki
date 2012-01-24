The navigation schema output by the OSCI Toolkit navigation module will conform with the [ePub3 Navigation Document Specification](http://idpf.org/epub/30/spec/epub30-contentdocs.html#sec-xhtml-nav).

Additional metadata for a content section is added with attributes of the form data-[name] on the \<a\> element linking to the content.

Example:

    <nav epub:type='toc' id='book-11-toc'>
      <h1>Table of Contents</h1>
        <ol>
          <li><a data-nid='12' data-mlid='389' data-length='0' data-subtree_length='66' data-timestamp='1327004893' href='/oscitoolkit//bodycopy'>Section 1</a>
            <ol>
              <li><a data-nid='6' data-mlid='373' data-length='0' data-subtree_length='0' data-timestamp='1327004989' href='/oscitoolkit//bodycopy'>Brevitas Similis Verto</a></li>
              <li><a data-nid='7' data-mlid='372' data-length='0' data-subtree_length='0' data-timestamp='1327004998' href='/oscitoolkit//bodycopy'>Causa Esse Ullamcorper</a></li>
              <li><a data-nid='10' data-mlid='369' data-length='66' data-subtree_length='66' data-timestamp='1327355244' href='/oscitoolkit//bodycopy'>Autem Refero Sit Vero</a></li>
            </ol>
          </li>
          <li><a data-nid='13' data-mlid='390' data-length='0' data-subtree_length='139' data-timestamp='1327004882' href='/oscitoolkit//bodycopy'>Section 2</a>
            <ol>
              <li><a data-nid='1' data-mlid='391' data-length='139' data-subtree_length='139' data-timestamp='1327348157' href='/oscitoolkit//bodycopy'>Dolus Nunc Pagus Qui</a></li>
              <li><a data-nid='8' data-mlid='371' data-length='0' data-subtree_length='0' data-timestamp='1327005051' href='/oscitoolkit//bodycopy'>Eligo Gemino Hos</a></li>
              <li><a data-nid='14' data-mlid='392' data-length='0' data-subtree_length='0' data-timestamp='1327005114' href='/oscitoolkit//bodycopy'>Sub section</a>
                <ol>
                  <li><a data-nid='9' data-mlid='370' data-length='0' data-subtree_length='0' data-timestamp='1327347380' href='/oscitoolkit//bodycopy'>Ideo Jus Ratis Veniam</a></li>
                </ol>
              </li>
           </ol>
         </li>
       </ol>
    </nav>


