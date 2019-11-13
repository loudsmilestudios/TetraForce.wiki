First off install [Tiled](https://www.mapeditor.org/).
1. Add a single 16x16 image to tiled/images/objects

2. Open tiled/objects.tsx with Tiled

3. Push the + button to add a new object.

4. Add the image placed in tiled/images/objects

5. Give it a custom property with the + button at the bottom of the properties window called "path" and set it to "res://tiles/chest.tscn" or whatever it is

6. If there are extra required variables to be passed through, you can also add them there. (make sure that your script has "tool" at the top)