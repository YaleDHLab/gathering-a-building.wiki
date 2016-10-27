In order to use ffmpeg to compile Autodesk images into a video, we must give each image to be included in the video an `n` digit suffix that indicates its frame number, such that the first frame of the video has (e.g.) suffix -001.png, and the last frame of the 128 frame video has suffix -128.png.

The following Python script can be used to rename the files from Autodesk with these suffixes:

```
import codecs, glob, sys, shutil, os

pngs = glob.glob(sys.argv[1] + "/*.png")

# for each image file, make sure it has an n digit integer
# in the filename to indicate the frame number

for c, png in enumerate(pngs):
  root_filename = "-".join(png.split("-")[:-1])
  idx = png.split("-")[-1].split(".png")[0]

  if len(idx) == 1:
    ext = "00" + idx
  elif len(idx) == 2:
    ext = "0" + idx
  else:
    ext = idx

  new_name = "image-sequence/" + os.path.basename(root_filename) + "-" + ext + ".png"

  print new_name
  shutil.copy(png, new_name)
```

Once the files all have an `n` digit frame identifier and have an otherwise common format, one can compile those images into a video with the following ffmpeg command ([documentation](http://trac.ffmpeg.org/wiki/Create%20a%20video%20slideshow%20from%20images)):

```
ffmpeg -framerate 24/1 -i gab-image-frame-number-%03d.png -c:v libx264 -r 30 -pix_fmt yuv420p intro-sequence.mp4
```

Here we assume each image has a three digit frame number, but this value can easily be adjusted in the script above and the ffmpeg command.

