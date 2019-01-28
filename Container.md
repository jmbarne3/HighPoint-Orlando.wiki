The `[container]` shortcode allows for the ability to add the Bootstrap 4 containers into page content, which is especially useful on the Full Width Template provided in the theme.

## Usage
`[container <attributes>]CONTENT[/container]`

All content that should be within the container needs to be in between the opening tag `[container]` and the closing tag `[/container]`. **Both tags must be present.** If the closing tag is missing, the rest of the page's layout, including the footer, can be effected.

### Attributes
| Attribute | Allowed Values | Default Value | Description |
| --- | --- | --- | --- |
| fluid | **true**/**false** | **false** | When fluid is set to the **true**, the container will use the full width of the screen. |
| class | Any valid CSS classes defined within the theme's stylesheet.| No Value | Allows for the addition of arbitrary CSS Classes. |
| style | Any valid HTML style. | No Value | Allows for the addition of arbitrary HTML styles. Should be used sparingly. |

### Examples

A standard, fixed container with content can be added as follows:

```
[container]
This is the content within the container.
[/container]
```

A fluid container with additional top padding can be added as follows:

```
[container fluid="true" class="pt-5"]
This is the content within the container.
[/container]
```
