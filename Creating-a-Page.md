WordPress Pages - as opposed to Posts - are intended for arbitrary content that doesn't fit into any other defined content type. In the case of this theme and its associated plugins, anything that's not a ministry, person or event will probably end up on a page.

## Page Fields

Pages, like most other content types in WordPress, have 2 primary fields: the **title** field and the **content** field. The **title** field is what you will see in the list of pages in the admin screen, and it also the heading of the page by default. The content field is the actual content that will appear on the page.

When you first create the page and add a title, a permalink will appear directly under the title. This is what the URL of the page will be after it's published. Sometimes it can be convenient to update a permalink in order to make it shorter, or easier to remember. The permalink can be edited without changing the title of the page by clicking on the edit button and entering a new slug.

## Adding Content

All content, excluding the header and footer of a page, is defined in the content wysiwyg (what you see is what you get). From within the wysiwyg, you can add headings, text, images, lists, blockquotes and format text in various ways. WordPress has [fairly extensive documentation](https://make.wordpress.org/support/user-manual/content/editors/visual-editor/#outdent-indent) on the wysiwyg, so standard WordPress functionality won't be convered here.

However, there are a number of shortcodes available for use with this theme - provided by various plugins - and the content wysiwyg is where you add these.

For a full explanation of shortcodes and a list the shortcodes provided by this theme's associated plugins, you can start reading on the [Shortcodes page](./Shortcodes).

In brief, a shortcode is special tag that allows content to be easily added to a page without having to mark up custom HTML. For example, WordPress provides a `[caption]` shortcode that, when wrapped around an image, will add a caption underneath the iamge:

```
[caption]<img src="/images/highpoint-church.jpg"> The Main Santurary of HighPoint Church[/caption]
```

In the above example, an image called "highpoint-church.jpg" would be displayed with the caption "The Main Sancturary of HighPoint Church" directly underneath the image.

### Adding Custom HTML

The wysiwyg has two modes it can be used in: "Visual" mode and "Text" mode. In visual mode, much of the HTML markup that is added using the various buttons and controls in the wysiwyg are rendered into the editor, so you get a feel for what they will look like.

> It's important to note that with this theme, the actual styles that are used when the page is rendered do not appear in the wysiwyg. So headers will potentially be slightly different sizes and colors by default, i.e. you don't specifically override the text size or color.

Text mode allows you to edit the HTML of the page directly. This can be particularly useful when wanting to override specific classes.

For example, if you highlight the text "Learn More About Us" in the wysiwyg and make it a "Heading 2" using the format dropdown, the HTML that will be generated will be visible in Text mode:

```
<h2>Learn More About Us</h2>
```

If you wanted this heading to be a heading 2 - which is important to search engines if it starts a major section of the page - but you want it to appear like a heading 3, you could add the `h3` class provided by the theme to override how the heading looks.

```
<h2 class="h3">Learn More About Us</h2>
```

As noted above, because the style being added is specific to the theme, there may not be a visible change in the Visual editor, but the heading will appear smaller when you preview or publish the page.
