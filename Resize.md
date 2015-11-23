##Use Cases

Assumption: There is an image at this full path */wwwroot/sites/mySite/images/sampleImage.jpg* and it has a width of 600px and a height of 400px

- Resize the image to fit in a container of width 450px and save it with different name.

   ```cfc
   //directory where the file lives
   dir = '/wwwroot/sites/mySite/images/';
   //Create component instance and load the image
   instance = new cf_imagen( dir, 'sampleImage.jpg', true );
   //Resize the image
   instance.resize( 450 );
   instance.save( 'myNewName.jpg' );
   ```
- Resize the image to fit in a container of height 350px and save it with different name.

   ```cfc
   //directory where the file lives
   dir = '/wwwroot/sites/mySite/images/';
   //Create component instance and load the image
   instance = new cf_imagen( dir, 'sampleImage.jpg', true );
   //Resize the image
   instance.resize( '', 350 );
   instance.save( 'myNewName.jpg' );
   ```
   
- Resize the image to fit in a container of width 350px and save it with different name, resize again the image to fit in 250px width container
 and save it to a different name.
   
   ```cfc
   //directory where the file lives
   dir = '/wwwroot/sites/mySite/images/';
   //Create component instance and load the image
   instance = new cf_imagen( dir, 'sampleImage.jpg', true );
   //Resize the image
   instance.resize( 350 );
   instance.save( 'myNewName.jpg' );
   instance.resize( 250 );
   instance.save( 'mySamallerImage.jpg' );
   ```
   
- Resize the image to fit in a container of width 300px and save it with different name at folder */wwwroot/sites/mySite/images/small/*
 and save it with different name.
   
   ```cfc
   //directory where the file lives
   dir = '/wwwroot/sites/mySite/images/';
   //Create component instance and load the image
   instance = new cf_imagen( dir, 'sampleImage.jpg', true );
   //Resize the image
   instance.resize( 300 );
   instance.save( '/wwwroot/sites/mySite/images/small/', 'mySmallImage.jpg' );
   ```
   
   