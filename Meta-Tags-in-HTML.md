## Meta Tags

The `<meta>` element is used to specify which character set is used, page description, keywords, author, and other metadata.

Metadata is used by browsers (how to display content), by search engines (keywords), and other web services.

**Example:**
Describe metadata within an HTML document:
```html
<head>
  <meta charset="UTF-8">
  <meta name="description" content="Free Web tutorials">
  <meta name="keywords" content="HTML, CSS, JavaScript">
  <meta name="author" content="John Doe">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
```

Metadata is data (information) about data.

`<meta>` tags always go inside the `<head>` element, and they provide metadata about the HTML document.

`<meta>` tags are typically used to specify character set, page description, keywords, author of the document, and viewport settings.

Metadata will not be displayed on the page, but is machine parsable.

Metadata is used by browsers (how to display content or reload page), search engines (keywords), and other web services.

HTML5 introduced a method to let web designers take control over the viewport (the user's visible area of a web page), through the `<meta>` tag (See "Setting The Viewport" example below).


### Adding Meta Tags to Your Documents

You can add metadata to your web pages by placing `<meta>` tags inside the header of the document which is represented by `<head>` and `</head>` tags. A meta tag can have following attributes in addition to core attributes −

1. **Name** - Name for the property. Can be anything. Examples include, keywords, description, author, revised, generator etc.
2. **content** - Specifies the property's value.
3. **scheme** - Specifies a scheme to interpret the property's value (as declared in the content attribute).
4. **http-equiv** - Used for http response message headers. For example, http-equiv can be used to refresh the page or to set a cookie. Values include content-type, expires, refresh and set-cookie.


Define the character set used:
```html
<meta charset="UTF-8">
```

Define a description of your web page:
```html
<meta name="description" content="Free Web tutorials">
```

Define keywords for search engines:
```html
<meta name="keywords" content="HTML, CSS, XML, JavaScript">
```

Define the author of a page:
```html
<meta name="author" content="John Doe">
```

Refresh document every 30 seconds:
```html
<meta http-equiv="refresh" content="30">
```
