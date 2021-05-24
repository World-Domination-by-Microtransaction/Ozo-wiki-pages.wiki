## Unity

<details>
  <summary>
    <strong>Problem</strong>: On windows, I can't build for linux with IL2CPP because some sysroot package is missing.
  </summary>

  **Solution**: Install [this package](https://docs.unity3d.com/Packages/com.unity.toolchain.win-x86_64-linux-x86_64@latest/) via the package-manager>click the plus symbol>add from git url>enter string like ```com.unity.toolchain.win-x86_64-linux-x86_64@0.1.14-preview```
</details>

<details>
  <summary>
    <strong>Problem</strong>: How do I update  my imported character with an additional animation.
  </summary>

  **Solution** : Replace the fbx in unity, by overwriting the existing fbx file with a new file in your OS file browser. Switch to unity, right click the object in the project window, select "reimport". Then left click it>inspector>import settings>animation tab>add a new clip, select new animation source (see picture below).

![image](https://user-images.githubusercontent.com/28339986/115137981-9a6efb80-a029-11eb-86b9-851fa2456a75.png)
</details>

<details>
  <summary>
    <strong>Problem</strong>: How do I import a unity package from Github with the package manager?
  </summary>
  <br>

  **Prerequisites**: The unity package in the git repo needs to have a package.json.

  **Howto**: In the package manager, click on the plus, "add package from git url", enter the url like so: `https://github.com/user/repo.git`

  **Variations**: 
  * The package you want to install is not in the root folder of the git repo: Enter the url like so: `https://github.com/user/repo.git?path=/example/folder`
  * The package you want to install is on a different branch: Enter like so: `https://github.com/user/repo.git#branchName`
</details>

<details>
  <summary>
    <strong>Problem</strong>:
  </summary>

  **Solution** :
</details>


## Blender
<details>
  <summary>
    <strong>Problem</strong>: Add IK to bones
  </summary>

  **Solution**: Go to pose mode, shift select two bones (e.g. foot control bone (has no parent) and shin), shift+I, add IK.
</details>

<details>
  <summary>
    <strong>Problem</strong>: Clear parent
  </summary>

  **Solution**: alt+P
</details>

<details>
  <summary>
    <strong>Problem</strong>: Symmetrize armature
  </summary>

  **Solution**: Select armature, go to edit mode, select bones, 3D Viewport>Armature>Symmetrize. Make sure to have named your bones with a .L or .R prefix for symmetric auto-naming.
</details>

<details>
  <summary>
    <strong>Problem</strong>: Reset bones in Pose mode
  </summary>

  **Solution**: Alt+G to reset translation, Alt+R to reset rotation, Alt+S to reset scale. Or: 3D Viewport>Change to pose mode>Pose>Clear Transform>All