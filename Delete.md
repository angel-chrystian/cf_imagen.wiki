Assumption: There is an image at this full path */wwwroot/sites/mySite/images/sampleImage.jpg*

- Delete the image

   ```cfc
   //directory where the file lives
   dir = '/wwwroot/sites/mySite/images/';
   //Create component instance and load the image
   instance = new cf_imagen( dir, 'sampleImage.jpg' );
   //Delete the image
   instance.delete();
   ```