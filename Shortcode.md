This plugin has a shortcode to insert caption information anywhere in a post. The shortcode's syntax is simple, with an emphasis on needing the least about of text possible.

The shortcode is available as of version 0.6.0.

# Base Syntax
The shortcode can be used without any attributes:

    [cc-featured-image-caption]

Which will output the full set of available caption information, including the source attribution link if specified. It will provide this information in full HTML markup, in keeping with [the plugin's HTML standard](https://github.com/cconover/wp-featured-image-caption/wiki/HTML).

# Formats
You can get caption information in two formats: HTML and plain text. The shortcode defaults to HTML, but if you want plain text you can specify that using the `format="plaintext"` attribute:

    [cc-featured-image-caption format="plaintext"]

# Flags
To keep the shortcode syntax simple, this shortcode uses abbreviated attributes to select specific caption data to output. That is, these attributes do not follow the key-value syntax, but instead use the declaration of the attribute itself as a selector. Because they are not written, nor do they behave, as attributes in the traditional manner, we refer to them as **flags**.

**Note:** All flags are optional, and are only used to filter for specific pieces of caption information. Omitting all flags will result in the shortcode's default of providing all available caption information in the requested format. If a flag is specified and the data corresponding to that flag is not present, the flag will be skipped.

## Available Flags
The following flags are available for all formats:

`caption-text`  
`source-text`

The following flags are format-specific:

`source-link`: HTML only  
`source-url`: Plain text only

## Flag Descriptions
Let's look at each flag's purpose.

`caption-text`: The text of the caption for the featured image.  
`source-text`: The text of the image source attribution information.  
`source-link`: A link, using HTML markup, to the image source. This requires the presence of both the source attribution text and URL in the caption data. If either is missing, this flag will not do anything.  
`source-url`: The source attribution URL, in plain text. **Important:** This flag cannot be used in conjunction with any other flag. Since this flag is only available for the plain text format, we want to avoid spitting out unattractive raw URLs along with our human-readable caption and source text.

## Flag Order
The order in which you declare flags **does not matter**. The plugin looks for the presence of each flag in its own order, and assembled the requested data in a pre-determined order and format. So if, for example, you wanted to place the source attribution information in front of the caption text, you would have to use two separate shortcodes, instead of changing the flag order.

## Flags Forcing Format
Since certain flags are only available for specific formats, the presence of any of these flags will force the format to align with their requirement.

These flags force the format in order of precedence, meaning that the highest priority flag to be encountered will force the format and ignore any other format-specific flags.

Here are the flags and their forced format, in order of precedence.

`source-link`: HTML  
`source-url`: Plain text

If you type `[cc-featured-image-caption source-link source-url]` you will get the HTML source link. If you type `[cc-featured-image-caption source-url source-link]` you will still get the HTML source link, since [the order of flags does not matter](#flag-order).

# Examples
In case you're still lost after reading all of that, let's look at some examples to clarify.

Just the caption text in HTML format:

    [cc-featured-image-caption caption-text]

Just the caption and source text, in HTML format:

    [cc-featured-image-caption caption-text source-text]

Just the source link (only available for HTML):

    [cc-featured-image-caption source-link]

Just the caption text, in plain text format:

    [cc-featured-image-caption caption-text format="plaintext"]

Just the source text, in plain text format:

    [cc-featured-image-caption source-text format="plaintext"]

Just the source URL (only available for plain text):

    [cc-featured-image-caption source-url]