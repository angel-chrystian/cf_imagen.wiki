##Use Cases

Assumption: The submitted form has a file field named *image*

- Upload an image and save it with a custom name in server keeping the original size.

   ```cfc
   //directory where the file will be uploaded
   dir = getDirectoryFromPath( getCurrentTemplatePath() ) & 'images/'; //Don't forget trailing slash
   //Create component instance
   instance = new cf_imagen( dir, 'myCustomName.jpg' );
   //Upload the image
   instance.upload( 'form.image' );
   ```
- Upload an image and save it with a custom name in server keeping the original size and create a thumbnail.

   ```cfc
   //directory where the file will be uploaded
   dir = getDirectoryFromPath( getCurrentTemplatePath() ) & 'images/'; //Don't forget trailing slash
   //Create component instance
   instance = new cf_imagen( dir, 'myCustomName.jpg' );
   //Upload the image
   instance.upload( fileField = 'form.image',
                     thumbnail = true );
   ```
   
- Upload and image, save it with a custom name and fixed width of 300px and create a thumbnail from the resized image.  
   
   ```cfc
   //directory where the file will be uploaded
   dir = getDirectoryFromPath( getCurrentTemplatePath() ) & 'images/'; //Don't forget trailing slash
   //Create component instance
   instance = new cf_imagen( dir, 'myCustomName.jpg' );
   //Upload the image
   instance.upload( 'form.image' );
   //Resize loaded image 
   instance.resize( 300 );
   //Create thumbnail, by default the name will be myCustomName_thumb.jpg according to the image name
   //Optional. If you want a custom name for the thumbnail set the thumbname property before creating the thumbnail.
   instance.setThumbname( 'myCustomThumbnailName.jpg' );
   //Write thumbnail to disk
   instance.createThumbnail();
   //Write image to disk
   instance.save();
   
   //If you want to save another smaller version of the image without submitting and uploading again
   //When working with images do not resize to bigger values because the image will be "pixelated", smaller values are OK.
   instance.resize( 150 );
   instance.save( 'myMediumImage.jpg' );
   ```
   