## HTML Images

### Insert Image

You can insert any image in your web page by using `<img>` tag. Following is the simple syntax to use this tag.

```hmtl
<img src = "Image URL" ... attributes-list/>
```
The `<img>` tag is an empty tag, which means that, it can contain only list of attributes and it has no closing tag.

**Example:**
```html
<!DOCTYPE html>
<html>

   <head>
      <title>Using Image in Webpage</title>
   </head>
	
   <body>
      <p>Simple Image Insert</p>
      <img src = "/html/images/test.png" alt = "Test Image" />
   </body>
	
</html>
```

You can use PNG, JPEG or GIF image file based on your comfort but make sure you specify correct image file name in src attribute. Image name is always case sensitive.

The alt attribute is a mandatory attribute which specifies an alternate text for an image, if the image cannot be displayed.


### Set Image Location

Usually we keep all the images in a separate directory. So let's keep HTML file test.html in our home directory and create a subdirectory images inside the home directory where we will keep our image test.png.

### Set Image Width/Height

You can set image width and height based on your requirement using width and height attributes. You can specify width and height of the image in terms of either pixels or percentage of its actual size.

### Set Image Border

By default, image will have a border around it, you can specify border thickness in terms of pixels using border attribute. A thickness of 0 means, no border around the picture.

### Set Image Alignment

By default, image will align at the left side of the page, but you can use align attribute to set it in the center or right.

