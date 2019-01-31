The HighPoint-Orlando Theme uses the standard color designations from Bootstrap 4 with an additional `complimentary` color added to it. In addition to providing the color palette itself, this page will also provide useful classes for changing background and text colors.

## The Color Palette

| Name | Hex Code | Color |
| ---- | ---- | ---- |
| primary | #ee801e | [[/images/primary.jpeg]] |
| complimentary | #148691 | [[/images/complimentary.jpeg]] |
| secondary | #d6d1ce | [[/images/secondary.jpeg]] |
| success | #28a745 | [[/images/success.jpeg]] |
| danger | #dc3545 | [[/images/danger.jpeg]] |
| warning | #ffc107 | [[/images/warning.jpeg]] |
| info | #17a2b8 | [[/images/info.jpeg]] |
| light| #f8f9fa | [[/images/light.jpeg]] |
| dark | #343a40 | [[/images/dark.jpeg]] |

## Color Utilities

There are a number of utilities available for changing colors. These are used by adding them to the `class` attribute on HTML elements or shortcodes that support a `class` attribute.

For example, to add a primary background to a div you can use the following HTML:

```
<div class="bg-primary">
    THIS IS THE INNER CONTENT
</div>
```

[[/images/primary-background.jpeg|Primary background with black text]]

Text color does not change automatically when a background color is set, so this would also need to added for most darker backgrounds:

[[/images/primary-background-white-text.jpeg|Primary background with white text]]

```
<div class="bg-primary text-white">
    THIS IS THE INNTER CONTENT
</div>
```

### Background Color

The following background classes are available:

| Class | Example |
| ---- | ---- |
| `bg-primary` | [[/images/primary.jpeg]] |
| `bg-complimentary` | [[/images/complimentary.jpeg]] |
| `bg-secondary` | [[/images/secondary.jpeg]] |
| `bg-success` | [[/images/success.jpeg]] |
| `bg-danger` | [[/images/danger.jpeg]] |
| `bg-warning` | [[/images/warning.jpeg]] |
| `bg-info` | [[/images/info.jpeg]] |
| `bg-light`| [[/images/light.jpeg]] |
| `bg-dark` | [[/images/dark.jpeg]] |

One additional background is also available and is used on the site's homepage at the time of the writing of this documentarion.

`bg-bloom`: Creates a gradient bloom of the primary color to black:

[[/images/bg-bloom.jpeg]]

### Text Color

The same colors apply to text as well (lighter texts have been given dark backgrounds for readability):

```
<p class="text-primary">This is some text</p>
<p class="text-complimentary">This is some text</p>
<p class="text-secondary bg-dark">This is some text</p>
<p class="text-success">This is some text</p>
<p class="text-danger">This is some text</p>
<p class="text-warning">This is some text</p>
<p class="text-info">This is some text</p>
<p class="text-light bg-dark">This is some text</p>
<p class="text-dark">This is some text</p>
```

[[/images/text-color.jpeg]]
