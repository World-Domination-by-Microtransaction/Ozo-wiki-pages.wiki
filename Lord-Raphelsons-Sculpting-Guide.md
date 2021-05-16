# How to transform a drawing into an game asset

I'm summarizing my experiences while learning how to sculpt in blender. This articles isn't a complete step by step guide, its just a rough outline that may help the future me or someone else when going through this process.


## Concept Art & Blueprints
Try to create an inner picture of who character is going to be and then create a drawing of the character. Reference Images can help if you're out of ideas ([Artstation](https://www.artstation.com/) has a lot of concept art). The goal of this drawing is to capture the essence of who your character is and also very importantly to find the exact proportions and shape of the character. 

Try to be as precise as possible, it helps a lot later to know as many details of how the shape of your character is supposed to look. Don't leave a lot of "blind spots": My experience was that all the things about my character, where I wasn't completely sure of how I want the shapes to look, turned out to be extremely hard to get them right when while sculpting. Don't rush this stage, I think you can save a lot of time getting this right.

I recommend drawing directly in Photoshop (good brushes) if you have a drawing tablet, you can keep drawing on new layers and fade out the old ones until you're happy with shape. At first sketch roughly and then add details to the characters like coloring, clothing, equipment...

Then create an orthogonal front- and sideview of the character with the right proportions, those sketches should be scaled the same and be matching in proportions (have correct proportions). Those images will be our blueprints inside Blender the will serve as the reference images when creating the basic shape of the model.


## Setup in Blender


## Creating the Basic Shapes


## Sculpting Rough


## Sculpting Detailed


## Retopo & Multires Modifiers


## Adding Clothing & Items


## Creating the UV Maps


## Texturing
### Texturing directly inside Blender for simple models
### Going from Blender into Substance & Baking the Maps
### Texturing in Substance Painter
### Exporting the Textures from Substance Painter & Setting up the Materials in Blender
### How to change Textures later


## Rigging the Character with Rigify
### Create the Armature
- Use enough Spine Bones, It will make it a bit easier to use IK systems in the game engine later. I think I only used two and my IK system had problems aiming the upper body without deforming the mesh too much.

- Don't connect the Tail to the Spine, parent it with an offset and don't active the **connect chain** field, since the bone-structure of the exported rig (with the arigify plugin) will then have a well orginized single chain of bones for the tail afterwards, which is useful if you want to access the tail-bones later in unity for procedural anmiation. Otherwise the bones of the tail will be parented the wrong way around, since it will count as part of the spine.

- If you create a zombie rig out of different rig parts, join different rig parts with ctrl-j in object mode. If there are weird issues in that the joined rig moves after joining and entering edit mode, check if you have accidently made some keyframes and if so, delete them before. Also apply rotation/location/scale before joining.

- **TODO:** There still is a problem, the bone that the tail is attached to can not be animated with procedural animation later in Unity when using "Tail Animator 2" for procedural animations. I didn't figure out yet how to solve this problem. Maybe trying to avoid parenting the tail to Spine altogether but that's problematic since it still would have to follow the hips movements... 

### Generate the Rig, Parenting, Weight Painting & Testing
- _How do Rigs work_: A rig deforms your mesh. The way it does that is through an armature-modifier that sits on you mesh that wants to be deformed. 

- Choose the armature you made and click on the Generate Rig Button in the **Rigify Buttons** menu, this will generate the Rig that has all the fancy controllers on it.

- Multiple select all the meshes you want to be deformed together with the Rig and ctrl-select the Rig in the end. Then right-click and choose **Parent with automatic weights**. This will parent all the meshes, then generate vertex groups for every bone and automatically try to do the weight painting for 
you. If you select empty groups, it will not weight paint anything and you will have to do all of this by hand. You should do it automatically and the fix problems and not do it from scratch.

- _Weight Painting_: In order for the mesh to deform with the Rig, you need to "tell" the mesh which bones have how much influence on the deformation of the mesh. This is done with weight painting, which is a mode in blender similar to the edit mode. In order to enter this mode you need to select a mesh (not a rig) and then select the mode from the mode-selection menu on the top left in the viewport. Every bone needs to have a vertex group, these are automatically created when you parent the meshes to the rig (with the right option, like for example automatic weights or empty groups). In the weight painting mode, you select a vertex group with the name of a bone and then you paint on the mesh with colors to signalize how much influence the bone has. 

- When weight painting its sometimes a good idea (especially for thinner areas of the mesh) to ensure that the **Front Faces Only** option is deselected. This will make it so you paint on both sides of the mesh at the same time and apply the weights the same.

- When weight painting you can at first select an rig and then the mesh and if you enter weight paining like this you can ctrl- select bones to see their influece (in the backround blender is just selecting the right vertex gruops that belong to that bone) and paint the weight for that specific bone. **Important**: If you use a rigify rig, you will have to select the right bone layer first, its the one with all the deform bones in it and normally this layer is disabled.

- If you want to have a second mesh deform the same like you first mesh (for example a shirt) you can transfer the weight from the first mesh to the second one. In order to do so, at first you need to delete any old vertex groups from the second group, also check that there are no old armature modifiers on it (if the second mesh isn't parented anymore it wouldn't really matter since that armature wouldn't have a rig couplet to it anyways, it just clutters the modifier tab which is a minor problem). Then reparent with empty groups, so there is no weight painting on the second mesh but all the vertex groups for all the bones exist. You have to select the weighted mesh first and then the desired mesh for the transfer. Then go into weight paint mode. Choose **Transfer Weights** from the weights dropdown menu. Change the source layers option to **By Name**, you can try out different projection methods if you want but the other settings were fine for me.

- The most **important** thing now is to really test all the movements/poses you know your character is supposed to able to make. I didn't really do this enough and probably would have better made some chances to the original armature or even the mesh at this point. It is frustrating when realizing only later that your character can't really punch since the shoulders are positioned a bit weird. Fix all the problems and test if the weight painting is ok. It is possible to change things later but it is easier at this point.

### How to change the Rig later
- When you change the original Armature and only add new bones, the easiest way do apply this change is to keep the meshes parented to the rig and regenerate the rigify rig and then overwrite the old rig. All of this is explained in more detail a bit later, but in essence all you have to do is afterwards is, reparent with empty group. Go into the rig and change the bone-layers from the controller layers into the deform layers, so you can see all the deform layers. Multiple select the rig and then the the mesh and enter weight painting. Shift select all the new bones and under the weigts menu assign "assing automatic from bones". If your character is made out of several meshes parented to one rig, you will have to redo this for all meshes being affected by the new bones.

- If your armature changes are more drastic, before reparenting you will have to unparent all your meshes that are currently parented to the Rigify-Rig and then multiple select all of the meshes. Delete the empty **Armature Deform** modifier on the that last selected mesh and press **Make Links** from the **Object** Menu (in object mode) and then choose **Modifiers**. This will delete all the armature modifiers from all of the selected meshes. The reason why this is good practice is because every time you unparent your meshes from a rig, it will leave back an empty armature modifier. If you want to completely remake all of the rig you should at this point also delete all vertex groups from all meshes that were parented to the rig. This will allow you to completely reparent with automatic weights (or in other ways).

- When regenerating the Rigify-Rig you can directly overwrite the existing Rigify-Rig, the option is under the advanced options in the **Rigify Button** menu. It's important that the old rig is visible, otherwise it will create a new one.

- If you add bones to a rig, re-parenting with **Empty Groups** will preserve the old vertex groups with their weight painting and only add new vertex groups (with no weight painting) to the new bones, which is what I was looking for. I found this to be extremely useful and I used this a lot.

- To then recalculate automatic weight painting for only a part of the model (for example for the newly added bones) at first reset the rig into the rest pose. A good way to to this only temporarily is by switching from **Pose Position** to **Rest Position** in the **Skeleton** menu in object mode. If you are using a rigify rig you must first make the deform bones visible in object mode, to do so enable the right layer the **Skeleton** menu. Then multiple select the parent rig and then the mesh you want to weight paint. Going into weight painting mode with those 2 objects selected will allow you to select bones inside the weight painting mode with _ctrl_ too see their weight paintings. You can multiple select several bones with _shift click_. Select the bones you want to recalculate the weight painting for and choose **Assign automatic from Bones** from the **Weights** menu. With a rigify rig you will have to manually do this one vertex group (of new bones and bones in the region of the new bones) after another.

- If you already have animations for your character, you will have to control if they still work probably adjust them.

- Changing/applying the scale of the rigify rig afterwards turned out extremely difficult/impossible. Even after trying to rescale the original armature and then generating a new rigify rig and then re-parenting the old resized mesh with empty groups I had weird distortions. I think it's probably easier to rescale later in the game engine then trying to rescale the rigify rig. So a lot of care should be taken to control the dimensions of your character for the original armature and the mesh before turning it into a rigify rig since this problem is completely avoidable this way.

- If you add fingers in a later step and the hand already has been weight painted before. Assign automatic weight painting to the hand and the new bones together. Otherwise if you only assign weight painting to the new bones, the fingers will pose/deform weird/not strong enough.

## Animating the Character
- If you use stretch bones or scaled bones. Take care to not accidently stretch IK and FK bones (that influence the same part of the model) at the same time, this led to weird stretching in unity while everything seemed fine in blender.

### How to change Animations later

## Exporting the character to Unity