## HTML Blocks

All the HTML elements can be categorized into two categories (a) Block Level Elements (b)Inline Elements.

### Block Elements

Block elements appear on the screen as if they have a line break before and after them. For example, the `<p>`, `<h1>`, `<h2>`, `<h3>`, `<h4>`, `<h5>`, `<h6>`, `<ul>`,`<ol>`, `<dl>`, `<pre>`,` <hr />`, `<blockquote>`, and `<address>` elements are all block level elements. They all start on their own new line, and anything that follows them appears on its own new line.

### Inline Elements

Inline elements, on the other hand, can appear within sentences and do not have to appear on a new line of their own. The `<b>`, `<i>`, `<u>`, `<em>`,`<strong>`, `<sup>`, `<sub>`, `<big>`, `<small>`, `<li>`, `<ins>`, `<del>`, `<code>`, `<cite>`, `<dfn>`, `<kbd>`, and `<var>` elements are all inline elements.

### Grouping HTML Elements

There are two important tags which we use very frequently to group various other HTML tags (i) `<div>` tag and (ii) `<span>` tag

### The `<div>` tag

This is the very important block level tag which plays a big role in grouping various other HTML tags and applying CSS on group of elements. Even now `<div>` tag can be used to create webpage layout where we define different parts (Left, Right, Top etc.) of the page using `<div>` tag. This tag does not provide any visual change on the block but this has more meaning when it is used with CSS.

### The `<span>` tag

The HTML `<span>` is an inline element and it can be used to group inline-elements in an HTML document. This tag also does not provide any visual change on the block but has more meaning when it is used with CSS.

The difference between the `<span>` tag and the `<div>` tag is that the `<span>` tag is used with inline elements whereas the `<div>` tag is used with block-level elements.


## HTML Background

By default, your webpage background is white in color. You may not like it, but no worries. HTML provides you following two good ways to decorate your webpage background.

* HTML Background with Colors
* HTML Background with Images

### Html Background with Colors

The bgcolor attribute is used to control the background of an HTML element, specifically page body and table backgrounds.

**Note** − The bgcolor attribute deprecated in HTML5. Do not use this attribute.
```html
<tagname bgcolor = "color_value"...>
```

This color_value can be given in any of the following formats −
```html
<!-- Format 1 - Use color name -->
<table bgcolor = "lime" >
 
<!-- Format 2 - Use hex value -->
<table bgcolor = "#f1f1f1" >
 
<!-- Format 3 - Use color value in RGB terms -->
<table bgcolor = "rgb(0,0,120)" >
```

## Html Background with Images

The background attribute can also be used to control the background of an HTML element, specifically page body and table backgrounds. You can specify an image to set background of your HTML page or table.

**Note** − The background attribute deprecated in HTML5. Do not use this attribute.

Following is the syntax to use background attribute with any HTML tag.

**Note** − The background attribute is deprecated and it is recommended to use Style Sheet for background setting.
```html
<tagname background = "Image URL"...>
```
The most frequently used image formats are JPEG, GIF and PNG images.
