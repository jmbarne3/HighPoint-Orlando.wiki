The `[button]` shortcode allows for the addition of styled button links within a page's content. Buttons come in a variety of styles and sizes, all of which are available by updating the attributes of the button shortcode.

## Usage
`[button <attributes>]BUTTON TEXT[/button]`

The button text needs to be in between the opening tag `[button]` and the closing tag `[/button]`. **Both tags must be present.** If the closing tag is missing, the remainder of the page may end up being included within the button text.

### Attributes

| Attribute | Allowed Values | Default Value | Description |
| --- | --- | --- | --- |
| href | Valid URLs | `#` | The URL that the button will link to. The default value of `#` will not link to anything. |
| new_window | **true**/**false** | **false** | Determines if the link will open in a new window or tab. |
| rel | See [the W3 description of rel values] for a list of possible values. The most commenly used it "nofollow" which prevent search engines from following the link. | No Value | Provides the relationship of the link to the current document. This value is often used to tell search engines whether the page being linked to is related to the site. |
| class | Valid CSS classes | No Value | Used to add additional CSS Classes to the link. |
| style | Valid HTML styles | No Value | Used to add additional arbitrary HTML styles. Should be used sparingly. |
| data_toggle | Valid data-toggle values used by Bootstrap's javascript components. | No Values | Some of Bootstrap's javascript components use the `data-toggle` attribute to determine if a button is used to open a dropdown menu, accordian or other various components. See [Bootstrap's component documentation](https://getbootstrap.com/docs/4.0/components/) for examples of when this can be used. |
| color | See the [Colors page](./Colors) for available colors. | primary | Determines which color will be used for the button |
| outline | **true**/**false** | **false** | Determines if the button will use the "Outline" style (see examples below). |
| block | **true**/**false** | **false** | Determines if the button will use the full width of the container or not. (see examples below). |
| size | **sm**/**md**/**lg** | **md** | Determines the size of the button. |

### Examples

*All examples are shown on a dark background for contrast purposes with the darker colors*

**Standard buttons of all colors**

```
[button class="mb-2" href="#"]Primary Button[/button]
[button class="mb-2" href="#" color="primary"]Primary Button[/button]
[button class="mb-2" href="#" color="complimentary"]Complimentary Button[/button]
[button class="mb-2" href="#" color="secondary"] Secondary Button[/button]
[button class="mb-2" href="#" color="success"]Success Button[/button]
[button class="mb-2" href="#" color="danger"]Danger Button[/button]
[button class="mb-2" href="#" color="warning"]Warning Button[/button]
[button class="mb-2" href="#" color="info"]Info Button[/button]
[button class="mb-2" href="#" color="light"]Light Button[/button]
[button class="mb-2" href="#" color="dark"]Dark Button[/button]
```

[[/images/buttons-standard.jpeg|All outline button colors]]

**Outline buttons of all colors**

```
[button href="#" outline="true"]Primary Button[/button]
[button href="#" color="primary" outline="true"]Primary Button[/button]
[button href="#" color="complimentary" outline="true"]Complimentary Button[/button]
[button href="#" color="secondary" outline="true"] Secondary Button[/button]
[button href="#" color="success" outline="true"]Success Button[/button]
[button href="#" color="danger" outline="true"]Danger Button[/button]
[button href="#" color="warning" outline="true"]Warning Button[/button]
[button href="#" color="info" outline="true"]Info Button[/button]
[button href="#" color="light" outline="true"]Light Button[/button]
[button href="#" color="dark" outline="true"]Dark Button[/button]
```

[[/images/buttons-outline.jpeg|All button colors]]

**Button Sizes**

```
[button href="#" size="sm"]Small Button[/button]
[button href="#"]Standard (Medium Button)[/button]
or
[button href="#" size="md"]Standard (Medium Button)[/button]
[button href="#" size="lg"]Large Button[/button]
```

[[/images/buttons-sizes.jpeg|All button sizes]]

**Block Buttons**

Block buttons will stretch the width of the container they're within.

```
[row]
    [col md="3" class="bg-light"]
        [button href="#" block="false"]Button Text[/button]
        <hr>
        [button href="#" block="true"]Button Text[/button]
    [/col]
    [col md="9" class="bg-secondary"]
        [button href="#" block="false"]Button Text[/button]
        <hr>
        [button href="#" block="true"]Button Text[/button]
    [/col]
[/row]
```

[[/images/buttons-block.jpeg|Buttons using the block true attribute]]
