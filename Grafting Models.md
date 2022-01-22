## Grafting Models Together with Weight Painting and Custom Normals

![](assets/markdown-img-paste-20220122142050667.png)

When two meshes are combined, the surface normals (what 3d models use to show what 'direction' a surface point of the model is facing) are smoothly interpolated from one point to the next. Sometimes you want this effect with two completely seperate meshes, but don't want to combine them fully. This guide will show you how to force the normals on one mesh to copy from another, making them appear to be one object despite physically being seperate.


### Say we start with the following two meshes:

![](assets/markdown-img-paste-20220122135709211.png)

First, in the Mesh Data properties panel, toward the bottom, open Geometry Data and check 'Add Custom Split Normal Data'. Do this for each of the models.

![](assets/markdown-img-paste-2022012214031482.png)

Blender won't show you custom normals unless Auto Smooth is enabled, so check that after. Set the angle to something arbitrarily high if you don't want sharp corners anywhere, like 180 degrees.

Next, on the model to be grafted, add a 'Data Transfer' modifier under the Modifiers panel. Set the 'source' to the larger mesh. Check 'Face Corner Data' and enable Custom Normals, and set Mapping to 'Nearest Face Interpolated'

![](assets/markdown-img-paste-20220122140712191.png)

If you go to the Material Preview view at this point, you'll see there's no clear seperation between the two objects... but also that the smaller object looks rather odd:

![](assets/markdown-img-paste-20220122140905525.png)

It's copied all of its surface direction from the lower mesh, but we only really want the vertices closest to it to do that. For that we will be using a vertex group.

Go back to the Object Data Properties panel, and create a new vertex group on your smaller mesh:

![](assets/markdown-img-paste-20220122141128607.png)

In the top left, switch to Weight Paint mode and start painting high weights on the area where the two meshes meet:

![](assets/markdown-img-paste-20220122141415792.png)

That's good, but might be a little harsh. Switch to the 'blur' tool and smooth it out a little, just like you would any other weight painting:

![](assets/markdown-img-paste-20220122141650773.png)

That's better. You'll probably want to keep the area closest to the larger mesh at around 1.0 weight, to avoid a visible seam anywhere.

Now simply go back to the Modifier panel, select your new vertex group in the Data Transfer modifier, and see the results!

![](assets/markdown-img-paste-20220122141847326.png)

That's it! To make them stick when exporting, you'll want to apply the modifier to make it actually overwrite the custom normal layer for the smaller object (small arrow to the right of DataTransfer).
