Want a quick start to using Gust Symbols? Look no further. Learn how to use Gust Symbols in your web-based projects.

## 1. Download Gust Symbols

Just head on over to our [latest release](https://github.com/CurbaiCode/Gust-Symbols/releases/latest/) and download the kit.

## 2. Set Up Your Code

### CSS

Import the CSS file in the `<head>` tag:

```html
<link rel="stylesheet" href="/path/to/gustsymbols.css">
```

### JS

Import the JS file at the end of the `<body>` tag:

```html
<script src="/path/to/gustsymbols.js"></script>
```

### HTML

Start adding symbols to your HTML:

```html
<i class="gs">circle</i>
```

or

```html
<i class="gsl">gust</i>
```

The class must always begin with `gs`, with the exception of using `gsl` instead for logos. You can find the names of the symbols [here](https://curbaicode.github.io/Gust-Symbols/). This example uses a typographical feature call ligatures, which allows the rendering of a symbol glyph simply by using its textual name. The replacement is done automatically by the web browser.

The symbols are `display: inline-block` and default to the current font size. You can control this by setting the `--gs-display` CSS variable.

---

Alternatively, you can use a `data-` HTML attribute to display symbols:

```html
<i class="gs" data-icon="circle"></i>
```

Symbols displayed using a `data-` attribute are `display: block` and default to the current font size.