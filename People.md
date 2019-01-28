The `[person]` and `[people-list]` shortcodes provides a quick way to display a person profile or profiles on a page. The shortcode supports custom layouts which can be added within a theme, however, the HighPoint-Orlando theme currently only support a default card layout.

## Usage (Person)
`[person <attributes>]`

The person shortcode does not support inner content.

### Attributes

| Attribute | Allowed Values | Default Value | Description |
| --- | --- | --- | --- |
| name_element | Valid HTML elements | `h3` | Allows the HTML element used to display the person's name to be updated. It is recommended a heading element - i.e. h1, h2, h3 - be used. |
| id | A valid person ID | No Value | The ID of the person to be displayed. If slug or name are also provided, the ID will be used. |
| slug | A valid person slug | No Value | The slug of the person to be displayed. |
| name | A valid person name | No Value | The name (post title) of the person to be displayed |
| layout | A valid person layout. Currently only 'default' is supported. | default | The layout to use when displaying the person card. |

The shortcode provides three ways of specifying which person to display: the person's `id`, `slug` or `name`.

The ID of the person can be found by going to the person object in the admin panel and copying the ID from the address bar. For example, in the following URL:

`http://highpointorlando.com/wp-admin/post.php?post=180&action=edit`

The post ID would be `180`.

The slug of the person can be found by editing the **Permalink** right underneath the Post Title field. If the person's name is "John Smith", the slug will mostly likely be `john-smith`.

The name of the person is the value in the Post Title field at the top of the admin screen. In the above example, "John Smith" would be the value to use.

It is recommended to use the ID of the person as often as possible, as this value will never change as long as the person post is not deleted.

### Examples

List a person with a post id of 180:

```
[person id="180"]
```

List a person with a post id of 180 using an h2 as the name_element:

```
[person id="180" name_element="h2"]
```

List a person with the slug "john-smith" with a name element of a span:

```
[person slug="john-smith" name_element="span"]
```

## Usage (People-List)

`[people-list <attributes>]`

The people-list shortcode does not support inner content.

### Attributes

| Attribute | Allowed Values | Default Value | Description |
| --- | --- | --- | --- |
| layout | Valid people-list layouts | default | The layout used to display the people list. Currently, only 'default' is supported. |
| person_layout | Valid person layouts | default | The layout used to display individual person objects within the list. Currently, only 'default' is supported. |
| name_element | Valid HTML elements | `h3` | The HTML element used for the person's name when displaying each person. |
| categories | Valid categories | No value | When provided, only people with the assigned category or categories will be displayed. |
| limit | Any number | No value | The number of people objects to retrieve and display. Useful if a layout supports paging. |
| offset | Any number | No value | The number of people to skip when retrieving objects. Useful if a layout supports paging. |

### Examples

List all people:

`[people-list]`

List the first 5 people in the "all people" list:

`[people-list limit="5"]`

List people 6-10 om the "all people" list:

`[people-list limit="5" offset="5"]`

List all people with the category "senior-staff":

`[people-list categories="senior-staff"]`
