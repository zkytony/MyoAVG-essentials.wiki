It is always sort of a pain to set up a brand new Microsoft VS project, not to mention for Myo. So here I am documenting how to do it step by step, based on my experience.

### Create a project
1. Open your Microsoft Visual Studio.
2. File > New > Project
3. Select Empty Project.
4. Enter project Name, Location, and Solution name below. If you forget, it will give you a name ProjectN, which is really not good looking. Suppose we call it **MyoProject** here.

### Download Myo SDK 
https://developer.thalmic.com/

1. Choose the right one for you. For setting up a MS VS project, you need to download Windows SDK xx.xx.xx (a zip file)

Note: Documentation of Myo SDK: https://developer.thalmic.com/docs/api_reference/platform/the-sdk.html


### Configure the project
1. Once you have created a VS project, move the myo-sdk-win-x.x.x folder to the directory `"path/to/MyoProject/MyoProject/"`
2. Right clock on `MyoProject` on the left panel, and go to `Properties`
3. In Configuration Properties > VC++ Directories 
 *  Include Directories: add the path to `include/` in the myo sdk folder. It should be something around myo-sdk-win-x.x.x/myo-sdk-win-x.x.x/include (Depends on your set up)

    * click on the drop down menu, and click <Edit...>. A dialog box pops up. Click on the white region at the top (A line should highlight as blue). Click the blue highlight again, and click the button with `...` on the right.

 * Library Directories: following similar steps as shown above, include `lib/` in the myo sdk folder
4. In Configuration Properties > C/C++ > General
 * Additional Include Directories: add the path to the `include/` again. (Not sure if necessary, but this works for me every time).
5. In Configuration Properties > Linker 
 * > General
   * Additional Library Directories: Add the path to `lib/`\
 * > Input
   * Additional Dependencies: Add `myo64.lib` or `myo32.lib` depending on your system
 * > System
   * SubSystem: Choose `Console (/SUBSYSTEM:CONSOLE)`, or other of your wish
 * **Note:** To have relative path, replace the path/to/MyoProject by **$(SolutionDir)**

6. Also copy `myo64.dll` or `myo32.dll` to the location where your program will execute. For example, in `Debug/`
7. Last and very important step: go to Build > Configuration Manager. In the Platform column, select <New...> and choose *x64*.

### If you get stuck on how to start, use Myo's hello world as a template