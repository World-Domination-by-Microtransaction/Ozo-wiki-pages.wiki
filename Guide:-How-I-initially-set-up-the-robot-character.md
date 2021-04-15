## Explaining the existing robot character example
The purpose of this guide is to explain how I've handeled the robot character, so you can use it as a reference, more or less, for your own character.
The existing robot character uses root motion. This means your animation actually has to move the character, and not just in-place movement. Usually done by parenting all root bones to a super-root bone and animate this one linearly. In the case of the robot, it travels 10 units in each direction (you'll see the number 10 again).

### Import a character
* In the "imports" folder the exported robot fbx from blender was initially dropped
* If you click it, in the [inspector window](https://docs.unity3d.com/Manual/UsingTheInspector.html) you'll see import settings. Under the tab "Rig" an avatar definition was created "from this model". Animation type was left generic. Also have a look at the animation tab to see which root transforms I baked into Pose and which not.
* Import your own character into unity, by dragging it from your file browser to the Imports folder in the [Project Window](https://docs.unity3d.com/Manual/ProjectView.html). Apply appropriate changes in the inspector/import settings.

### Create your character prefab
* Drag the imported fbx into the [hierarchy window](https://docs.unity3d.com/Manual/Hierarchy.html), have a look at your marvellous character in the scene view.
* Compare it with the robot character. This one is not in the hierarchy anymore (yours won't be too later), so you'll have to inspect it in the project window>Prefabs>robot_char_prefab_with_rootMotion.
(* Why is there a robot char in the Imports, but also in the Prefabs folder? After I've imported it and configured it in the scene view (adding components and such) I dragged it into the Prefabs folder, to create a "Prefab variant", which creates a new prefab.)
* You'll see the robot character has a couple of components. Add Rigidbody, Box/Capsule collider, Animator (if it doesn't have one already) and PlayerInput Component. Turn off gravity in the Rigidbody component, scale and position the collider appropriately. Add the "Gravity Attractee" Script.

#### The Animator component
* The animator component applies the imported animations to your model. With **root motion** activated it also moves the model and calculates the necessary velocities. To move your character in 3d space, you can regardless of animations move it via a skript by just changing its position/velocity/acceleration, or in the case of **root motion** delegate this task to the animator component. This example applies the latter variant as mentioned. We'll still highjack the produced velocities to append our own stuff. Advantage of using root motion is having no slipping feet. Matching the speed of your character by programming it seperatly could be more difficult if your character doesn't move at a linear speed (not the case with the robot). Heres a video: https://www.youtube.com/watch?v=j7XZ3Q8JNfM.
* The animator component needs an **"Animator Controller"**. Use the existing one in the Animation folder, or create your own with Create>Animator Controller. Using the existing one might work, but probably not a 100% because it's adapted to the animations. Keep in mind that if you use it and change it, you'll also change it for the robot character.

#### The Animator Controller
* The animator controller is basically a state machine where you define how and why your different animations get blended. E.g. your first "state" you'll want to be an idle animation. Then if you press a button you'll want to transition into a new state "strike enemy" which playes a hitting animation and after that one is finished transition back to idle. Just examples. It's a bit more complicated, for the movement I've used a blend tree where it's able to blend seamlessly between the running and the strafing animation. Everything based on 2 axis, so later on the x and y values from wasd or a gamepad stick can control this blending. If you take a peek you'll see the number 10 everywhere. I can recommend this guy's videos about animation in general: https://www.youtube.com/watch?v=-FhvQDqmgmU&list=PLwyUzJb_FNeTQwyGujWRLqnfKpV-cj-eO .

#### The Movement Controller Skript
* In the beginning there is input coming from the Input system. The PlayerInput component calls OnJumpInput()/OnCrouchinput()/OnMoveInput(). Let's start with OnMovementInput. Here the field targetMovementInput is reassigned with the values from wasd/gamepad-stick.
* ProcessMoveInputs() is called every frame (by the Update() method). Here we lerp between the new targetMovementInput and the previous currentMovementInput to get the new currentMovementInput. We then use it to steer the animator component, to go ahead and animate.
* The animator component itself then calls OnAnimatorMove(). Here we add the deltaPosition to the position of our rigid body if the char is on the ground. And use the velocity of the animator to influence our air control velocity vector. The character already moves now.
* If you go to ApplyMovement() (which is called every frame by Update()), you'll see that here we'll use the air control vector to apply a force to the rigid body, if we're not grounded. the air control vector is then reset (its x and z components, the y component is reset somewhere else).
* HandleLookInputs(), also called each frame by Update() is to differentiate between mouse and gamepade input devices and to apply the inputs.
* OnJumpInput(): If the character is grounded, apply an impulse in y direction once. If it's not grounded and we haven't released the jump button, we write the y component of the air control vector. If it's not grounded and we released the jump button, we reset the y component of the air control vector.
* OnCrouchInput(): You should be able to follow this on your own now.
* IsGrounded(): Make a raycast from the bottom of ankles of the character downwards. If it collides, we are grounded. Use Debug.DrawRay to adjust the ray vor your model, the necessary "isGroundedRayOriginOffset" variables are exposed to the unity editor.

#### The Player Input Component
* Copy the values from the one on the robot character.
* For "Camera" drag in the camera that follows your character. This is needed for the automatic splitscreen behaviour. You'll have to create this camera first, and make it a child of your character (unless you go for a different setup e.g. than the robot character).
* On the robot char, int he PlayerInput Component, click on "Events" and then "PlayerInputActions". There you see how "Movement" and "Jump" are referencing the "OnMove" and "OnJump" Method from the controller script. Make it so with your own.

Drag your character into the Prefabs folder, answer "yes make variant" if it asks. Now you have a neat prefab of your character with all needed scripts and bolts. Delete your character in the hierarchy view.

In the hierarchy window>Player Manager>Player Input Manager drag your prefab into the "Player Prefab" field. Now your character spawns if players join.
