![image](https://user-images.githubusercontent.com/1109288/97830517-147d1500-1c82-11eb-8b20-feba732ad672.png)

This is a non-destructive way to produce an optimized variant of (almost) any avatar.

Features:
- Instantly duplicate and decimate any model, without affecting the original
- Bake the original in Object coordinates, decimate, then rebake to Tangent coordinates, making the copy shade much like the original
- Combines all meshes into one UV space, so the resulting mesh is setup to use a single material
  - Optionally enlarges all vertex groups from the "Head" bone and all children, so the face looks detailed even only baking to 1024x1024 textures
  - Uses UVPackmaster where available for extra efficient UVMaps
- 'Autodetect' buttons for Desktop and Quest, which look through all materials in all meshes in your model and selects which bake passes are relevant to your model (not including Ambient Occlusion)
  - Once passes are determined, organizes the Alpha pack settings to have the most efficient possible configuration
  - Also sets texture resolution and tri counts to meet 'Excellent' ratings on their relevant platforms
- Bake almost every pass supported by the Standard shader
  - Diffuse (color)
  - Normals (combining both the original material normals and the difference caused by decimation)
  - Smoothness (created by inverting the result of a Roughness bake)
    - Optionally bake to either Diffuse or Metallic alpha
  - Ambient Occlusion, with an option prevent the eyes from baking to avoid eye socket shadows being baked over the surface
  - 'Quest diffuse' - Ambient occlusion isn't supported on Quest, but since Quest worlds are discouraged from using any realtime lights, you get almost the same effect by pre-multiplying in the AO against the diffuse, at the selected opacity (equivalent to the slider in Unity)
  - Transparency - Not a native pass in Blender, so we temporarily swap the Roughness and Alpha channels for any Principled BSDF node in the model.
    - Optionally pack to Diffuse alpha
  - Metallic - Not a native pass in Blender, so we temporarily swap the Roughness and Metallic channels for any Principled BSDF node in the model.
  - Emission
- Uses the new 'Smart' decimation mode, preserving visemes/blend shapes
- Creates a new material setup to show you how the new textures are supposed to be plugged into Unity

For most people, all you'll have to do is click either 'Quest' or 'Desktop' and then click 'Copy and Bake' and the resulting avatar will be spat out after Blender finishes rendering it!

Some results, with the relevant autodetected settings for Quest:
![image](https://user-images.githubusercontent.com/1109288/97831246-48593a00-1c84-11eb-8aae-16a66394d5f2.png)
![image](https://user-images.githubusercontent.com/1109288/97838363-e6ed9700-1c94-11eb-9383-e4725c26ab43.png)
56k tris, 3 materials @ 4096x4096, 2 meshes -> 5k tris, 1 material @ 1024x1024, 1 mesh
![image](https://user-images.githubusercontent.com/1109288/97831354-9a9a5b00-1c84-11eb-837f-8cfe35333db9.png)
40k tris, 1 material @ 4096x4096, 1 mesh -> 5k tris, 1 material @ 1024x1024, 1 mesh
![image](https://user-images.githubusercontent.com/1109288/97836846-03d49b00-1c92-11eb-9e9f-b30ad8eccaf7.png)
34k tris, 1 material @ 2048x2048, 1 mesh -> 5k tris, 1 material @ 1024x1024, 1 mesh
![image](https://user-images.githubusercontent.com/1109288/97838178-865e5a00-1c94-11eb-83c7-2cf191065f49.png)
Same as above, with with baked-in AO (model's skirt has some normal issues, ignore that)
Output textures for the above:
![image](https://user-images.githubusercontent.com/1109288/97838545-3e8c0280-1c95-11eb-8b37-9667d282f812.png)
![image](https://user-images.githubusercontent.com/1109288/97838579-5499c300-1c95-11eb-8b80-67e98aa30ddf.png)
![image](https://user-images.githubusercontent.com/1109288/97838795-c70aa300-1c95-11eb-8efa-078f221c976b.png)
![image](https://user-images.githubusercontent.com/1109288/97838817-d7228280-1c95-11eb-94c3-ae3259f51275.png)

To-dos:
- ~~Localization strings need to moved to en_US~~ Done
- ~~Recently switched "Prioritize face" from just ["Head", "LeftEye" and "RightEye"] and it seems a bit buggier, may switch it back.~~ 
- ~~not exactly sure what the copyright message is supposed to say, name-wise?~~

Future development:
- I'd like to add an option to simplify the armature by merging weights to parents for all non-Humanoid bones, so the Quest version produced is always Excellent-rated (for any non-AV3 avatar)
- ~~It might be possible to weight decimation on 'how likely this vertex is to be animated', still fiddling with that.~~ Edit: done!
- 'Advanced' submenu exposing things like sample count, custom passes, etc
- Detail mask baking (will have to be a more manual process)
- Method to bake diffuse (and/or AO) to vertex colors, since quest shaders support those without needing an extra texture