## When linking a C#/.NET MSVC project against a static (.lib) or dynamic (.dll) library, several methods exist depending on your situation. 
________________________________________________________________________________________________________________________________________________________
### If have the library in the form of a vcxproj, then your work is essentially done! 

 - Right click on your solution in the menu on the right hand side
 - Click 'add existing item'
 - find the vcx proj of the library you want to link and add it to the solution
 - Now that project should show up in the list of vs projects in your solution file
 - Now, right click the project that needs the library, and select 'add references'
 - Select your library.
 - This will automatically set the library as a build dependency of the project and tell the linker all the information it needs to compile. You're done!
