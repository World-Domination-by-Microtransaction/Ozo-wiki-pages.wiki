## Unity

* **Problem**: On windows, I can't build for linux with IL2CPP because some sysroot package is missing.

  **Solution**:
  Install [this package](https://docs.unity3d.com/Packages/com.unity.toolchain.win-x86_64-linux-x86_64@latest/) via the package-manager>click the plus symbol>add from git url>enter string like ```com.unity.toolchain.win-x86_64-linux-x86_64@0.1.14-preview```

* **Problem**:

  **Solution**:


## Blender
* **Problem**: Add IK to bones

  **Solution**: Go to pose mode, shift select two bones (e.g. foot control bone (has no parent) and shin), shift+I, add IK.

* **Problem**: Clear parent

  **Solution**: alt+P

* **Problem**: Symmetrize armature

  **Solution**: Select armature, go to edit mode, select bones, 3D Viewport>Armature>Symmetrize. Make sure to have named your bones with a .L or .R prefix for symmetric auto-naming.

* **Problem**: Reset bones in Pose mode

  **Solution**: Alt+G to reset translation, Alt+R to reset rotation, Alt+S to reset scale. Or: 3D Viewport>Change to pose mode>Pose>Clear Transform>All