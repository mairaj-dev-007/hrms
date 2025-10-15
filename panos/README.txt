PANORAMIC IMAGES FOLDER
========================

Place your 360-degree panoramic images here.

REQUIREMENTS:
-------------
- Format: JPG or PNG (JPG recommended for file size)
- Projection: Equirectangular (360° x 180°)
- Aspect Ratio: 2:1 (width:height)
- Resolution:
  * Minimum: 4096 x 2048 pixels
  * Recommended: 8192 x 4096 pixels
  * Maximum: 16384 x 8192 pixels (for high-quality)

NAMING:
-------
Name your files according to your scene IDs in js/config.js:
- scene1.jpg
- scene2.jpg
- scene3.jpg
- etc.

Or use descriptive names and update config.js accordingly:
- living-room.jpg
- kitchen.jpg
- bedroom.jpg

WHERE TO GET 360 IMAGES:
------------------------
1. Flickr 360: https://www.flickr.com/groups/equirectangular/
2. Poly Haven HDRIs: https://polyhaven.com/hdris
3. Your own 360 camera (Ricoh Theta, Insta360, etc.)
4. Panorama stitching software (PTGui, Hugin)

OPTIMIZATION:
-------------
Before adding images, optimize them:
- Use 80-85% JPG quality
- Keep file size under 5MB per image
- Use image editing software to reduce file size

Example using ImageMagick:
convert input.jpg -quality 80 -resize 8192x4096 output.jpg

TESTING:
--------
For quick testing without real images, you can use placeholder images,
but the tour will show a black screen or errors. Always test with real
360 images for accurate results.
