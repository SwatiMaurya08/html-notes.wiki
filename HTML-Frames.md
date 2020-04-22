## HTML Frames

HTML frames are used to divide your browser window into multiple sections where each section can load a separate HTML document. A collection of frames in the browser window is known as a frameset. The window is divided into frames in a similar way the tables are organized: into rows and columns.


## Disadvantages of Frames

1. There are few drawbacks with using frames, so it's never recommended to use frames in your webpages −

2. Some smaller devices cannot cope with frames often because their screen is not big enough to be divided up.

3. Sometimes your page will be displayed differently on different computers due to different screen resolution.

4. The browser's back button might not work as the user hopes.

5. There are still few browsers that do not support frame technology.

### Creating Frames

To use frames on a page we use `<frameset>` tag instead of `<body>` tag. The `<frameset>` tag defines, how to divide the window into frames. The rows attribute of `<frameset>` tag defines horizontal frames and cols attribute defines vertical frames. Each frame is indicated by <frame> tag and it defines which HTML document shall open into the frame.

**Note** − The `<frame>` tag deprecated in HTML5. Do not use this element.

### The `<frameset>` Tag Attributes

1. **rows**

This attribute works just like the cols attribute and takes the same values, but it is used to specify the rows in the frameset. For example, to create two horizontal frames, use rows = "10%, 90%". You can specify the height of each row in the same way as explained above for columns.

	
2. **border**

This attribute specifies the width of the border of each frame in pixels. For example, border = "5". A value of zero means no border.

3. **frameborder**

This attribute specifies whether a three-dimensional border should be displayed between frames. This attribute takes value either 1 (yes) or 0 (no). For example frameborder = "0" specifies no border.

4. **framespacing**

This attribute specifies the amount of space between frames in a frameset. This can take any integer value. For example framespacing = "10" means there should be 10 pixels spacing between each frames.

### The `<frame>` Tag Attributes

1. **src**

This attribute is used to give the file name that should be loaded in the frame. Its value can be any URL. For example, src = "/html/top_frame.htm" will load an HTML file available in html directory.

2. **name**

This attribute allows you to give a name to a frame. It is used to indicate which frame a document should be loaded into. This is especially important when you want to create links in one frame that load pages into an another frame, in which case the second frame needs a name to identify itself as the target of the link.

3. **frameborder**

This attribute specifies whether or not the borders of that frame are shown; it overrides the value given in the frameborder attribute on the `<frameset>` tag if one is given, and this can take values either 1 (yes) or 0 (no).

4. **marginwidth**

This attribute allows you to specify the width of the space between the left and right of the frame's borders and the frame's content. The value is given in pixels. For example marginwidth = "10".

### Frame's name and target attributes

One of the most popular uses of frames is to place navigation bars in one frame and then load main pages into a separate frame.

### Frame's name and target attributes

One of the most popular uses of frames is to place navigation bars in one frame and then load main pages into a separate frame.

# HTML Iframes

You can define an inline frame with HTML tag `<iframe>`. The `<iframe>` tag is not somehow related to `<frameset>` tag, instead, it can appear anywhere in your document. The `<iframe>` tag defines a rectangular region within the document in which the browser can display a separate document, including scrollbars and borders. An inline frame is used to embed another document within the current HTML document.

The src attribute is used to specify the URL of the document that occupies the inline frame.

