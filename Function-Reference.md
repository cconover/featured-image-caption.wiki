This plugin has functions available to integrate the plugin into other themes and plugins.

# cc_featured_image_caption()
Get the caption for the featured image.

## Arguments
`echo` boolean *(Optional)*  
Default: `true`

Whether to display the result on screen, or return the result.

`html` boolean *(Optional)*  
Default: `true`

Whether the result should be in HTML markup. If `false`, the raw array of caption data will come back, and `echo` is `false`.

# cc_has_featured_image_caption()
**DEPRECATED**

This function is no longer needed, and is only retained to prevent `undefined function` errors for those still using it in their code. It **DOES NOT** actually check whether a featured image caption is set, but returns `true` immediately to allow the plugin to proceed.

Since the plugin was rewritten in [v0.5.0](https://github.com/cconover/wp-featured-image-caption/releases/tag/v0.5.0), checks for caption data occur as part of the plugin's core functionality. If no caption data is set, nothing is output.