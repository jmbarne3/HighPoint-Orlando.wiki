The HighPoint-Orlando Theme uses the standard color designations from Bootstrap 4 with an additional `complimentary` color added to it. In addition to providing the color palette itself, this page will also provide useful classes for changing background and text colors.

## The Color Palette

| Name | Color |
| ---- | ---- |
| primary | <div style="background: #ee801e; color: #fff; padding: 1em 2em; text-align: center;">#ee801e</div> |
| complimentary | <div style="background: #148691; color: #fff; padding: 1em 2em;">#148691</div> |
| secondary | <div style="background: #d6d1ce; color: #000; padding: 1em 2em;">#d6d1ce</div> |
| success | <div style="background: #28a745; color: #fff; padding: 1em 2em;">#28a745</div> |
| danger | <div style="background: #dc3545; color: #fff; padding: 1em 2em;">#dc3545</div> |
| warning | <div style="background: #ffc107; color: #000; padding: 1em 2em;">#ffc107</div> |
| info | <div style="background: #17a2b8; color: #fff; padding: 1em 2em;">#17a2b8</div> |
| light | <div style="background: #f8f9fa; color: #000; padding: 1em 2em;">#f8f9fa</div> |
| dark | <div style="background: #343a40; color: #fff; padding: 1em 2em;">#343a40</div> |

## Color Utilities

There are a number of utilities available for changing colors. These are used by adding them to the `class` attribute on HTML elements or shortcodes that support a `class` attribute.

For example, to add a primary background to a div you can use the following HTML:

```
<div class="bg-primary">
    THIS IS THE INNER CONTENT
</div>
```

[[/images/primary-background.png|Primary background with black text]]

Text color does not change automatically when a background color is set, so this would also need to added for most darker backgrounds:

[[/images/primary-background-white-text.png|Primary background with white text]]

```
<div class="bg-primary text-white">
    THIS IS THE INNTER CONTENT
</div>
```

### Background Color

The following background classes are available:

| Class | Example |
| ---- | ---- |
| `bg-primary` | <div style="background: #ee801e; color: white; padding: .5em 1em;">Text</div> |
| `bg-complimentary` | <div style="background: #148691; color: white; padding: .5em 1em;">Text</div> |
| `bg-secondary` | <div style="background: #d6d1ce; color: black; padding: .5em 1em;">Text</div> |
| `bg-success` | <div style="background: #28a745; color: white; padding: .5em 1em;">Text</div> |
| `bg-danger` | <div style="background: #dc3545; color: white; padding: .5em 1em;">Text</div> |
| `bg-warning` | <div style="background: #ffc107; color: black; padding: .5em 1em;">Text</div> |
| `bg-info` | <div style="background: #17a2b8; color: white; padding: .5em 1em;">Text</div> |
| `bg-light` | <div style="background: #f8f9fa; color: black; padding: .5em 1em;">Text</div> |
| `bg-dark` | <div style="background: #343a40; color: white; padding: .5em 1em;">Text</div> |

One additional background is also available and is used on the site's homepage at the time of the writing of this documentarion.

`bg-bloom`: Creates a gradient bloom of the primary color to black:

<div style="linear-gradient(175deg, $black 0%,#231504 60%,#8e5c11 75%,$primary 100%); min-height: 200px; width: 100%;">
    Content
</div>

### Text Color

