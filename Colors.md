The HighPoint-Orlando Theme uses the standard color designations from Bootstrap 4 with an additional `complimentary` color added to it. In addition to providing the color palette itself, this page will also provide useful classes for changing background and text colors.

## The Color Palette

| Name | Hex Code | Color |
| ---- | ---- | ---- |
| primary | #ee801e | [[/images/primary.png]] |
| complimentary | #148691 | [[/images/complimentary.png]] |
| secondary | #d6d1ce | [[/images/secondary.png]] |
| success | #28a745 | [[/images/success.png]] |
| danger | #dc3545 | [[/images/danger.png]] |
| warning | #ffc107 | [[/images/warning.png]] |
| info | #17a2b8 | [[/images/info.png]] |
| light| #f8f9fa | [[/images/light.png]] |
| dark | #343a40 | [[/images/dark.png]] |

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
| `bg-primary` | #ee801e | [[/images/primary.png]] |
| `bg-complimentary` | #148691 | [[/images/complimentary.png]] |
| `bg-secondary` | #d6d1ce | [[/images/secondary.png]] |
| `bg-success` | #28a745 | [[/images/success.png]] |
| `bg-danger` | #dc3545 | [[/images/danger.png]] |
| `bg-warning` | #ffc107 | [[/images/warning.png]] |
| `bg-info` | #17a2b8 | [[/images/info.png]] |
| `bg-light`| #f8f9fa | [[/images/light.png]] |
| `bg-dark` | #343a40 | [[/images/dark.png]] |

One additional background is also available and is used on the site's homepage at the time of the writing of this documentarion.

`bg-bloom`: Creates a gradient bloom of the primary color to black:

<div style="linear-gradient(175deg, $black 0%,#231504 60%,#8e5c11 75%,$primary 100%); min-height: 200px; width: 100%;">
    Content
</div>

### Text Color

