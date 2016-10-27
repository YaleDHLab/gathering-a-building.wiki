If one has GDAL installed, the following command will transform a geotiff image into depth tiles that can be loaded into S3 and then fed to the client application:

```
gdal2tiles.py -z 13-18 -w none TIFF-FILENAME-HERE.tif
```