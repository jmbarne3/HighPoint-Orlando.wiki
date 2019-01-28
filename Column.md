The `[col]` shortcode allows for the addition of Bootstrap 4 columns for content layout. For more information regarding rows and columns, see the [Layout page](./Layout).

## Usage
`[col <attributes>]CONTENT</col>`

All content that should be within the columns needs to be in between the opening tag `[col]` and the closing tag `[/col]`. **Both tags must be present.** If the closing tag is missing, html will continue to be included in the column until another closing tag is on the page, cauing layout issues.

### Attributes

| Attribute | Allowed Values | Default Value | Description |
| --- | --- | --- | --- |
| xs | 1-12 and *none* | No Value | Provides the column size at the `xs` (phone) screen size. |
| sm | 1-12 and *non* | No Value | Provides the column size at the `sm` (landscape phone) screen size. |
| md | 1-12 and *non* | No Value | Provides the column size at the `md` (tablet phone) screen size. |
| lg | 1-12 and *non* | No Value | Provides the column size at the `lg` (desktop phone) screen size. |
| xl | 1-12 and *non* | No Value | Provides the column size at the `xl` (large desktop phone) screen size. |
| xs_offset | 1-12 | No Value | The amount of grid spaces the column should be offset by at the `xs` screen size. The offset will be from the left. |
| sm_offset | 1-12 | No Value | The amount of grid spaces the column should be offset by at the `sm` screen size. The offset will be from the left. |
| md_offset | 1-12 | No Value | The amount of grid spaces the column should be offset by at the `md` screen size. The offset will be from the left. |
| lg_offset | 1-12 | No Value | The amount of grid spaces the column should be offset by at the `lg` screen size. The offset will be from the left. |
| xl_offset | 1-12 | No Value | The amount of grid spaces the column should be offset by at the `xl` screen size. The offset will be from the left. |

### Examples

All the below examples will include the `[row]` shortcode. For more information, read the [documentation on the shortcode](./Row) and review the [Layout documentation](./Layout).

#### Create three equal sized columns at the `md` (tablet) breakpoint:

```
[row]
    [col md="none"]
        Content
    [/col]
    [col md="none"]
        Content
    [/col]
    [col md="none"]
        Content
    [/col]
[/row]
```

#### Create two columns, one that's 1/3 of the container size, the other 2/3 at the `md` breakpoint:

```
[row]
    [col md="4"]
        Content
    [/col]
    [col md="8"]
        Content
    [/col]
[/row]
```

#### Create two columns at `md` breakpoint and three columns at `lg` breakpoint and up:

```
[row]
    [col md="6" lg="4"]
        Content
    [/col]
    [col md="6" lg="4"]
        Content
    [/col]
[/row]
```
