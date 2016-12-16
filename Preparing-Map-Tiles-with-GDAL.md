#### Installing GDAL on OSX
`brew install gdal`  
`pip install --global-option=build_ext --global-option="-L/usr/local/include/gdal/" 'gdal==1.9.1'`

#### Creating map tiles with GDAL
If one has GDAL installed, the following command will transform a geotiff image into depth tiles that can be loaded into S3 and then fed to the client application:

```
gdal2tiles.py -z 13-18 -w none TIFF-FILENAME-HERE.tif
```