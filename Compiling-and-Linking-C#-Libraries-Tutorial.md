## When linking a C#/.NET MSVC project against a static (.lib) or dynamic (.dll) library, several methods exist depending on your situation. 

### Scenario 1: The library is in the form of a vcxproj, (your work is essentially done!) 

 - Right click on your solution in the menu on the right hand side
 - Click 'add existing item'
 - find the vcx proj of the library you want to link and add it to the solution
 - Now that project should show up in the list of vs projects in your solution file
 - Now, right click the project that needs the library, and select 'add references'
 - Select your library.
 - This will automatically set the library as a build dependency of the project and tell the linker all the information it needs to compile. You're done!

### Scenario 2: The library is distributed as a Cmake project

 - First, set the build configuration to the appropriate values (x86 or x64 release.)
 - Now, in the VS Cmake settings found in the project tab at the top, verify that build_shared_libs is enabled if you intend to compile to a .dll, otherwise, leave this setting disabled. 
- If the library does not compile to MSVC projects already (.sln, .vcxproj), then you will need to add "--visual studio 2019" to the cmake command arguments in the same settings GUI.
- Once you have done all of this, check the library specific settings found in a window in the settings, to verify that it is configured to the way you'd like it to be. 
- Now, you can run the build command with "ctrl+shift+b" or simply by pressing build at the top of VS. 
- This will produce a build folder in your library. Inside of this folder, you should find the vcxprojs you intended to compile. 
 - Now, copy all of the necessary files over (still contained in a single folder) into the folder of your solution, and follow the steps from scenario #1.