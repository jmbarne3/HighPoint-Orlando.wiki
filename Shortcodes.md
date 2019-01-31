The WP Bootstrap Shortcodes plugin provides some basic shortcodes for laying out content on pages, as well as adding simple components into pages such as button links.

## What is a Shortcode

Shortcodes are WordPress specific codes that are used to add content onto pages. A shortcode can be added to a page by placing the code and any *attributes* in between opening and closing brackets with any inner content put in between opening and closing shortcodes. For example, the WP Bootstrap Shortcodes plugin provides a `button` shortcode that in it's simpliest form would look like this:

```
[button href="https://github.com/jmbarne3/HighPoint-Orlando/wiki/"]HighPoint Wiki[/button]
```

This shortcode would create a button on the page with some default stylings on the page:

[[/images/button-shortcode-ex.jpeg|Button Shortcode Example]]

The text directly after the opening bracket is the shortcode: `[button`. The next portion is the `href` attribute, which sets the URL of the link: `href="https://github.com/jmbarne3/..."`. The text within the opening and closing tags - `[button href...]HighPoint Wiki[/button]` is the *inner content*, and is available on many shortcodes to specify the content of the component being added, in this case the button text. Whenever using inner content, a closing shortcode is required: `[/button]`.

There are a number of shortcodes that don't require any inner content. In these cases the shortcode can be added without a closing tag: `[shortcode attribute="value"]`. One example of this is the `youtube` shortcode. The following shortcode would add an embedded YouTube video: `[audio src="some-audio.mp3"]`. Documentation for the provided WordPress shortcodes can be found on the [WordPress codex](https://codex.wordpress.org/Shortcode).
