# About cf_imagen
A component that manipulates images with ColdFusion and Lucee.
## Platform requirements
- ColdFusion 10+
- Lucee 4.5+
## Getting started
An instance of this component must be created with two arguments:

1. Working directory.

   This may not exist in the server, if the directory does not exist it will be created; this case is used when a new image needs to be uploaded to the server.  
If you want to manipulate an existing image on the server, the full path to the image must be provided to the component so this working directory must exist.
2. Image name

   If the image does not exist, this argument will be used to name an image uploaded with upload() function; if the image exists a ColdFusion image instance will be created from it in order to be manipulated.

All examples will be written in cfscript, so to create an instance of the component

```cfc
//Get the full path to the current template and add the images directory to it
dir = getDirectoryFromPath( getCurrentTemplatePath() ) & 'images/';
//Create the object
myInstance = new cf_imagen( dir, 'myFile.jpg' )
```    
Refer to the examples folder in repository to see the code or visit here to check live working examples http://elangelito.mx/examples/cf_imagen/