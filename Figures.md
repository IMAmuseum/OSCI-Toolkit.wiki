All figures have a few parameters which are set in the authoring interface. The type of asset to be included in the figure defines the figure type.

## Defining a new figure type

To define a new figure type, it is necessary to create the Asset content type to contain the figure content, and then to implement a module that defines a couple of hooks that are used by OSCI Tk to collect the information needed to display and bundle the content.

### hook_osci_tk_figure_content($args) 

$args = array('item' => (a Drupal figure field element))

This hook should render the content for the figure, based on the asset type, and return the markup. See the example in osci_tk_utility.module.

### hook_osci_tk_figure_resources($figure)

$figure is a Drupal figure field element

This hook should return an array that describes the resources required to render the figure. The return value must have the form:

```
    array(
      'content_doc_media_type' => (null|'mime-type'), 
      'items' => array(
        array('media-type' => 'mime-type',
              'filename' => 'public://drupal-file-uri',
              'url' => 'http://url-to-file'
        ),
        ...
      )
    )
```

If content_doc_media_type is set to null, OSCI Tk will not generate a figure content document. One example of this case is a video figure, which will be added to the content using the HTML5 video tag. The implementation can be seen in osci_tk_utility_module.





