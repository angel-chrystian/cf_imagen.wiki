# API
##Properties
- **directory**. Working directory.
- **name**. Name that will be used to save the image or the name of the loaded image.
- **thumbName**. Name that will be used to save the thumbnail.
- **imageInstance**. ColdFusion image variable that holds the loaded image in the component.
- **thumbInstance**. ColdFusion image variable that holds the thumbnail.

##Functions
**`init( required string directory, required string name, boolean instantiate )`**

####Description
Component constructor, creates an instance of the component and loads an image if exists.

####Arguments
- **directory**: Full path of the working directory where the image will be saved or the image that will be manipulated lives.
- **name**: Name of the image to load, or the name of the image to be saved when uploading including extension.
- **instantiate**: (optional) It must be true if the image already exists in the server. Defaults to *false*.

**Returns**: An instance of the component, if the image already existed will be loaded in it. 

---
**`setInstance( required any Image )`**

####Description
If you have a ColdFusion image in a variable that needs to be manipulated, load it in the component with this function.

####Arguments
- **Image**: ColdFusion image variable.

**Returns**: Nothing

---
**`resize( width, height, quality )`**

####Description
Resizes the loaded image. This is a wrapper of the `imageScaleToFit()` if only width is provided the width of the image will be fixed to this parameter value in pixels 
and the height will be calculated to maintain proportions. 
If only height is provided the height of the image will be fixed to this parameter value in pixels and the width will be calculated to maintain proportions. 

####Arguments
- **width**: (Optional if height is provided). Integer value in pixels to resize the image width.
- **height**: (Optional if width is provided). Integer value in pixels to resize the image height.
- **quality**: (Optional) valid quality parameter of the *imageScaleToFit()* function. Defaults to *highestQuality*

**Returns**: Nothing

---
**`save( string name,
         string directory,
         numeric quality,
         boolean overwrite )`**

####Description
Writes the loaded image to disk.  The name of the saved image will be the one provided in the init constructor, but it can be changed if the
argument *name* of this function is provided, the same goes for the directory where the image will be saved.   
You can also change the name if the `setName()` function is called before calling this function. ie. `setName('myNewName.jpg')`

####Arguments
- **name**. (Optional) Name to use when saving the image to disc.
- **directory**. (Optional) Full path where the image will be saved.
- **quality**. (Optional) Value Between 0 and 1. Defaults to 1
- **overwrite**. (Optional) If true, the image will overwrite an existing file with the same name, if false throws an error. Defaults to *true*

**Returns**: Nothing

---
**`upload( string fileField,
           string destination,
           string nameConflict,
           string accept,
           boolean thumbnail)`**

####Description
Uploads an image contained in the *fileField* variable from a form with *enctype="multipart/form-data"*, by default it will be uploaded to the working directory
specified in the constructor, but can be changed if *destination* argument is provided.  
It can also create a thumbnail if needed.

####Arguments
- **fileField**. Name of the variable that holds the image uploaded from the form. ie. 'FORM.image'.
- **destination**.  (Optional) Full path where the image will be uploaded on server, if omitted working directory specified in constructor will be used. 
- **nameConflict**. (Optional) String that indicates how the component will behave if a file with the same name already exists. [overwrite|error|skip|makeUnique] defaults to *overwrite*.
- **accept**. (Optional) MIME type to accept, defaults to *image/jpg,image/jpeg,image/gif,image/png,application/pdf*.
- **thumbnail**. (Optional) If true, creates a thumbnail with the format \<name\>_thumb.\<extension\>, defaults to *false*.

**Returns**: Nothing.

---
**`delete()`**
####Description
Deletes an image from server, the component with look for the file pointed by the properties \<directory\>/\<name\>

**Returns**: Nothing.

---
**`createThumbnail( numeric width, numeric height, numeric ratio )`**

####Description
Generates a smaller version (thumbnail) of the loaded image and writes it on disc with \<name\>_thumb.\<extension\> at the working directory. The new size will be calculated by
dividing the actual width of the loaded image by 1.618 twice, why this ratio?, well it happens to be the golden ratio, and thats how nature would create
the next smaller fractals of some figure, but you can change it for a number of your choice.  
After been saved, the thumbnail image is loaded in the component.

####Arguments
- **width**. (Optional) Integer number in pixels that will define the width of the thumbnail, calculated automatically if omitted.
- **height**. (Optional) Integer number in pixels that will define the height of the thumbnail, calculated automatically if omitted.
- **ratio**. (Optional) Float number used to calculate the width an height of the thumbnail automatically. Defaults to *1.618*

**Returns**: Nothing.

---
**`hasThumb()`**

####Description
Returns *true* if the loaded image has a thumbnail on disc, it looks for a file pointed by \<direcory\>/\<name\>_thumb.\<extension\>

**Returns**: Boolean

---
**`getInfo()`**

####Description
Returns a structure with metadata about the loaded image like *width, height, name, directory, source, transparency* etc...

**Returns**: Structure

---
**`getThumbInfo()`**

####Description
Returns a structure with metadata about the thumbnail loaded like *width, height, name, directory, source, transparency* etc...

**Returns**: Structure

---
**`isLandscape()`**

####Description
Returns true if the width of the loaded image is larger than the height.

**Returns**: Boolean.

---
**`isPortrait()`**

####Description
Returns true if the height of the loaded image is larger than the width.

**Returns**: Boolean.

---

```
createImageWatermark( required string watermark,
                      string horizontalPosition,
                      string verticalPosition,
                      string width,
                      string height,
                      boolean transparency,
                      string colorTransparency,
                      string destination,
                      string name )
```

####Description
Takes the full path of an imaged saved on the server and pastes it on the loaded image at a designated vertical and horizontal position, the resulting merged
image can be resized and saved in a different path with different name.  
For ColdFusion only, you can set a transparent color in the watermark, this is useful when you whant for watermark an image with a white background and you
want to get ride of it.

####Arguments
- **watermark**. Full path to the image you want to use for watermark.
- **horizontalPosition**. (Optional) String name of the horizontal position [ left | center | right ]. Defaults to *right*.
- **verticalPosition**. (Optional) String name of the vertical position [ top | middle | bottom ]. Defaults to *bottom*.
- **width**. (Optional) Integer in pixels of the final width of the merged image, if omitted the loaded image width is kept.
- **height**. (Optional) Integer in pixels of the final height of the merged image, if omitted the loaded image height is kept.
- **transparency**. (Optional only for ColdFusion) If true the *colorTransparency* argument is used to apply transparency to the watermark. Defaults to *false*.
- **colorTransparency**. (Optional) Valid CSS/HTML color name to make transparent in the watermark. Defaults to *white*.
- **destination**. (Optional) Full path where the image result will be saved, if omitted the working directory will be used.
- **name**. (Optional) Name of the image result that will be saved, if omitted the actual name property of the component will be used.

**Returns**: Nothing.

---
```
createTextWatermark( required string text,
                     string horizontalPosition,
                     string verticalPosition,
                     struct textOptions,
                     string color,
                     string destination,
                     string name )
```                             

####Description
Inserts a string text as watermark in the image, position only works for coldfusion as lucee does not return the size of the text from the imageDrawText function.

####Arguments
- **text**. Text to be added as watermark.
- **horizontalPosition**. (Optional) String name of the horizontal position [ left | center | right ]. Defaults to *right*.
- **verticalPosition**. (Optional) String name of the vertical position [ top | middle | bottom ]. Defaults to *bottom*.
- **textOptions**. (Optional) Structure with the options to format the text.
   - font. Font name defaults to *monospace*
   - size. Integer number in points. Defaults to 10
   - style. *bold | italic | boldItalic | plain (default)*
   - strikethrough. *yes | no*
   - underline. *yes | no*
- **color**. (Optional) Color of the text. Defaults to *white*.
- **destination**. (Optional) Full path where the image result will be saved, if omitted the working directory will be used.
- **name**. (Optional) Name of the image result that will be saved, if omitted the actual name property of the component will be used.