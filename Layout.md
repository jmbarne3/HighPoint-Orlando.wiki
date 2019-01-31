There are three primary layout shortcodes provided by the WP Bootstrap Shortcodes plugin: the `container`, `row` and `col` shortcodes. These three shortcodes provide a convenient way to add the primary layout components for [Bootstrap 4's grid system](https://getbootstrap.com/docs/4.0/layout/grid/), which provides the responsive layout for this theme. A brief explanation of the grid system will be provided here, but a more detailed explanation can be found in the [Bootstrap 4 documentation](https://getbootstrap.com/docs/4.0/layout/grid/#how-it-works).

## How the Grid System Works

Laying out content with Bootstrap involves placing content horizontally within columns and vertically within rows. Each row can contain 12 columns before the content will wrap underneath. This grid system can additionally extend from one end of the screen to the other or be contained within a centered, fixed width container.

### Containers

There are two types of containers available in Bootstrap 4: the `container-fluid`, which will allow content to extend horizontally across the entire available width of the screen, and the `container`, which will contain the content within a 1140px box centered on the screen.

The default page layout in the HighPoint-Orlando theme wraps all the content in a `container`, centering the content within the 1140px content box. The `Full Width Template` does not add this wrapper, allowing for full width content. The `[container]` shortcode can then be used to center content when desired.

Additional CSS classes and styles can be added to the `[container]` shortcode to provide additional padding and margin, for example.

[Read More About the Container Shortcode](./Container)

### Rows

Bootstrap rows are *required* when using columns to horizontally arrange content. Rows also allow for specific vertical arrangement of content. Consider the following layout for example:

```
CONTENT [BLANK SPACE]
CONTENT CONTENT
```

In the above example, in order to force the second row of content to appear below the first - therefore leaving the desired blank space - you can wrap each row of content in a `row`.

```
[row]
    [col md="6"]
        CONTENT
    [/col]
[/row]
[row]
    [col md="6"]
        CONTENT
    [/col]
    [col md="6"]
        CONTENT
    [/col]
[/row]
```

[[/images/rows-ex.jpeg]]

The above code will create two rows, with 3 columns, each taking up half the width of the container.

[Read More about the Row Shortcode](./Row)

### Cols (Columns)

Columns provide the ability to arrange content horizontally within the grid system. The grid is evenly devided into 12 columns, and content can be placed onto any combination of column widths within the 12 column grid. For example, you could layout content into 2 or 3 evenly divided contents using the following:

```
[row]
    [col md="6"]
        CONTENT
    [/col]
    [col md="6"]
        CONTENT
    [/col]
[/row]
[row]
    [col md="4"]
        CONTENT
    [/col]
    [col md="4"]
        CONTENT
    [/col]
    [col md="4"]
        CONTENT
    [/col]
[/row]
```

[[/images/columns-ex.jpeg]]

In the above example, the first row would be divided into two equal columns and the second tow into three equal columns. In the above example the content would only be laid out this way on large tablets and desktops. Smaller screens, such as cell phones would see each column stacked on top of each other in the order they appear in the markup. More on responsive layouts below.

In addition to the responsive layout utilities described in the next section, the `[col]` shortcode has additional attributes for adding classes and html styles.

[Read More about the Col Shortcode](./Column)

#### Responsive Column Utilities

The Bootstrap Grid system additionally allows for different column sizes at various screen sizes. As a general rule, columns for desktop screen sizes can be defined using the `md` attribute, allowing for horizontal layouts at the larger screen sizes and stacked content at smaller screen sizes. However, more granular control of the layout can be accomplished by defining the column sizes specifically for other screen sizes.

The list of responsive breakpoints can be found on the [Bootstrap 4 documentation](https://getbootstrap.com/docs/4.0/layout/overview/#responsive-breakpoints), but for reference, the table below provides a good cheat sheet:

| Breakpoint | Device | Width |
|------------|--------|-------|
| xs | Mobile | 0px - 575px |
| sm | Landscape Phones | 576px - 767px |
| md | Tablets | 768px - 991px |
| lg | Desktops | 992px - 1199px |
| xl | Large Desktops | 1200px+ |

These breakpoints can be used to provide unique layouts for each screen size. For example, if a list of cards are being placed on the page, and the desired layouts are as follows:

* Large Desktops: 6 Cards per row
* Desktops: 4 Cards per row
* Tablets: 3 Cards per row
* Landscape Phones: 2 Cards per row
* Portait phones: 1 card per row

You could achieve this layout using the following markup:

```
[row]
    [col sm="6" md="4" lg="3" xl="2"]
        <!-- Card markup here -->
    [/col]
    [col sm="6" md="4" lg="3" xl="2"]
        <!-- Card markup here -->
    [/col]
    [col sm="6" md="4" lg="3" xl="2"]
        <!-- Card markup here -->
    [/col]
    ...
[/row]
```

**Cards at the xl (large desktop) screen size**
[[/images/responsive-layout-xl.jpeg|Responsive layout at xl breakpoint]]

**Cards at the lg (desktop) screen size**
[[/images/responsive-layout-lg.jpeg|Responsive layout at lg breakpoit]]

**Cards at the md (tablet) screen size**
[[/images/responsive-layout-md.jpeg|Responsive layout at md breakpoit]]

**Cards at the sm (portrait phone) screen size**
[[/images/responsive-layout-sm.jpeg|Responsive layout at sm breakpoit]]

**Cards at the xs (phone) screen size**
[[/images/responsive-layout-xs.jpeg|Responsive layout at xs breakpoit]]

It should be noted that the `xs` screen size isn't provided in the above shortcodes. This is because the default column size is 12 when not provided, so it's not necessary to provide this value unless you're overriding a lower screen size value specifically.

#### Mobile First Approach

Bootstrap 4 takes a mobile first approach to layout. Keeping in mind that the default column size is 12 at the `xs` breakpoint, the column size by default is 12 for *all* breakpoints until it is override at a higher breakpoint. Below are some examples of what to expect when setting column sizes:

##### Example 1

```
[col md="6"]CONTENT[/col]
```

| Breakpoint | Column Size |
| --- | --- |
| xs | 12 |
| sm | 12 |
| md | 6 |
| lg | 6 |
| xl | 6 |

The default column size of 12 at `xs` is applied up until the overriden breakpoint, in this case the tablet `md` breakpoint. From that point on the column of 6 is used.

##### Example 2

```
[col sm="4" lg="2" xl="1"]CONTENT[/col]
```

| Breakpoint | Column Size |
| --- | --- |
| xs | 12 |
| sm | 4 |
| md | 4 |
| lg | 2 |
| xl | 1 |

In this example, the default column of 12 at `xs` is applied until it is overriden at the `sm` breakpoint. The `sm` column size of 4 is applied to the `md` breakpoint because no specific `md` column size is provided. The column size then changes to 2 at the `lg` breakpoint, and then again to 1 at the `xl` breakpoint.

#### Automatic Columns

It is also possible to allow content to be laid out evenly without providing specific column sizes. This can be useful when wanting to layout content that doesn't evenly divide into 12. This is accomplished by passing in the value `none` into the appropriate breakpoint attribute:

```
[row]
    [col md="none"]Content 1[/col]
    [col md="none"]Content 2[/col]
    [col md="none"]Content 3[/col]
    [col md="none"]Content 4[/col]
    [col md="none"]Content 5[/col]
[/row]
```

**Columns of equal width are created from the md (desktop) screen size and up.**
[[images/layout-auto-lg.jpeg|Automatic Columns Layout at lg screen size]]

**Columns will wrap to the next row to prevent content from being clipped.**
[[images/layout-auto-md.jpeg|Automatic Columns Layout at md screen size]]

**At screen sizes below md, the content will stack as usual.**
[[images/layout-auto-xs.jpeg|Automatic Columns Layout at xs and sm screen sizes]]

Content sizes can also be mixed in to allow for equal column sizes with the remaining available space after defining a column.

```
[row]
    [col md="none"]<div class="bg-primary p-5">Content 1</div>[/col]
    [col md="none"]<div class="bg-secondary p-5">Content 2</div>[/col]
    [col md="6"]<div class="bg-success p-5">Content 3</div>[/col]
[/row]
```

**Two columns of equal width with a third column with half width at lg screen size.**
[[images/layout-auto-mixed-lg.jpeg|Automatic Columns layout with fixed size on one column at lg screen size]]

**Columns will wrap to the next row to prevent content from being clipped.**
[[images/layout-auto-mixed-md.jpeg|Automatic Columns layout with fixed size on one column at md screen size]]

**At screen sizes below md, the content will stack as usual.**
[[images/layout-auto-mixed-xs.jpeg|Automatic Columns layout with fixed size on one column at xs and sm screen sizes]]
