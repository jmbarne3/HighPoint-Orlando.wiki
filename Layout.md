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

[[/images/rows-ex.png]]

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

[[/images/columns-ex.png]]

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
|----|----|----|
