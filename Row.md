The `[row]` shortcode allows for the addition of Bootstrap 4 rows for content layout. For more information regarding rows and columns, see the [Layout page](./Layout).

## Usage

`[row <attributes>]CONTENT[/row]`

All content that should be within the container needs to be in between the opening tag `[row]` and the closing tag `[/row]`. **Both tags must be present.** If the closing tag is missing, the rest of the page's layout, including the footer, can be effected.

### Attributes

| Attribute | Allowed Values | Default Value | Description |
| --- | --- | --- | --- |
| class | Any valid CSS classes defined within the theme's stylesheet.| No Value | Allows for the addition of arbitrary CSS Classes. |
| style | Any valid HTML style. | No Value | Allows for the addition of arbitrary HTML styles. Should be used sparingly. |

### Example

Most of the time, the defaults are all that is needed in layout out content. To add a default row with no additional classes or styles, add the following:

```
[row]
This is the content within the row
[/row]
```

If additional classes are needed, for example additional margin on a row, use the `class` attribute:

```
[row class="mb-1"]
This is the content within the row. The mb-1 class adds a small amount of margin to the bottom of the row
[/row]
```
