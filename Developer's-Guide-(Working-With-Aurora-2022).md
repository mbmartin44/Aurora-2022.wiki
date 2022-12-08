**NOTE:** If you have not gone through the introductory _[Getting Started Walkthrough](https://github.com/mbmartin44/Aurora-2022/wiki/Getting-Started-Walkthrough)_, then please start there!

**It is assumed in this tutorial that you are able to open the Aurora 2022 Unity project and successfully compile it in Unity!**

# Getting Started With Developing in Unity & VS2019

1. The recommended first step to development is to locate and select "**Generate C# Project**" in the "**Assets**" menu at the top of the Unity editor.

![image](https://user-images.githubusercontent.com/72426318/206325343-ef65c48d-6967-4f8d-a5dc-0a09f0ab0e6c.png)

* This action will cause Unity to generate a new VS2019 [Solution File](https://learn.microsoft.com/en-us/visualstudio/extensibility/internals/solution-dot-sln-file?view=vs-2022) and 2 new [Visual C# projects](https://learn.microsoft.com/en-us/aspnet/web-forms/overview/deployment/web-deployment-in-the-enterprise/understanding-the-project-file). 

* _The generated solution will be automatically opened in Visual Studio._

* Once Visual Studio finishes loading the new solution, you should see a 
[Virtual Folder](https://www.cathrinewilhelmsen.net/organizing-visual-studio-projects-solution-folders/) on the right-hand side called "_Subsystems_" as shown in the image below. 
    
* _This virtual folder contains the individual subsystem projects, as well as the 2 Unity-generated projects, and exists only for house-keeping and organization._

![image](https://user-images.githubusercontent.com/72426318/206497828-b97c0bda-6a94-4aa8-8be0-98b5b1536618.png)

##  Aurora 2022 Automation & Backend Scripting

* _At this point, you might be wondering the "how's", "what's", and "why's" of the things I'm describing, and while a proper explanation will take us on a bit of a tangent, now seems to be as good a time as any for explaining [Unity Editor Scripting](https://learn.unity.com/tutorial/editor-scripting) and what facilities were implemented for Aurora 2022's build automation process._

### _So Let's Start With Some Context_

Since one of our primary design goals was to build **modular software**, I decided that we would implement ours subsystems as individual Visual Studio projects, and that we would manage them in the **Subsystems.sln** file. 

_And, while this is a great approach, the use of Unity introduces several unique challenges._


***
*     The Unity-generated solution file (UnityProject.sln) did not contain our subsystems projects, and there was no simple way to tell Unity to find 
       and add them to the generated solution.

* The issue here was that changes made to our subsystem code were not quickly reflected in the Unity editor. To make our changes to the subsystems visible to the Unity application code at that time, we had to build the subsystem project as a class library [.dll](https://learn.microsoft.com/en-us/dotnet/core/tutorials/library-with-visual-studio?pivots=dotnet-7-0), and then **manually** copy that dll into the **assets** folder of our repository.

* Additionally, without having the subsystems in the generated projects, we couldn't trigger a system-wide build with a proper incremental build & link process, which is most easily accomplished with [Project References](https://learn.microsoft.com/en-us/visualstudio/ide/managing-references-in-a-project?view=vs-2022) in Visual Studio. 

_The figure below shows Aurora 2022's logical project structure prior to the work done for build integration and automation._

![solFigure](https://user-images.githubusercontent.com/72426318/206531851-42ed0fac-7d7c-4762-b8fd-c62a4fbf4b69.png)

***

### Improving The Situation (Part 1)

* The first improvement that I identified as a necessity was to somehow synthesize the Unity-generated solution file with the **Subsystems.sln** file 
  contained in the Subsystems folder.

* Incredibly, when looking for solutions to this problem, I found an open-source project that offered the exact functionality that I needed.
* [Solution Merge](https://github.com/Cysharp/SlnMerge) -> _Author Credits:_ [Cysharp, Inc.](https://github.com/Cysharp)

_You can see what this library accomplishes for us in the figure shown below._

![image](https://user-images.githubusercontent.com/72426318/206538459-68bf56e1-4b5e-4e71-8692-ab36161a505a.png)

* With this new feature, can now work on both subsystem and application development, as well as subsystems integration from one intuitive workspace!

### _However, this improvement illuminated another major flaw in our build architecture!_

_The generated projects did not have_ **project-references** _to our subsystems, and it was infeasible to manually re-add them each time the project files were regenerated._

**This was a big problem for several reasons:**
*     Without properly linking the subsystem libraries to our application projects, we couldn't actually make use of their code. 
*     Build-ordering/linking can't easily be done properly without project references.
*     It made the process of writing and testing code VERY slow.

_Consequently, it became my highest priority task, as these issues were hindering the entire development process._

*** 

### Improving The Situation (Part 2)

After a substantial amount of investigation, I discovered that Unity provides facilities for altering/scripting the behavior of the editor to some degree.

* [Editor scripting](https://learn.unity.com/tutorial/editor-scripting) helps you customize and extend the Unity editor to make it easier to use on your projects.

**In my case, this functionality allowed me to create 2 important scripts:**

* [ProjectGenerationHook.cs](https://github.com/mbmartin44/Aurora-2022/blob/main/UnityProject/Assets/Editor/ProjectGenerationHook.cs)
* [SolutionGenerationHook.cs](https://github.com/mbmartin44/Aurora-2022/blob/main/UnityProject/Assets/Editor/SolutionGenerationHook.cs)

### So Let's Walkthrough What These Scripts Do: 

1. _Using the _**Solution hook**_, we add the external project to the solution._

![image](https://user-images.githubusercontent.com/72426318/206546009-10a6511d-abe5-4939-9331-634f4b54ad1d.png)

2. _Using the_ **Project hook**_, we add the external project as a reference._

![image](https://user-images.githubusercontent.com/72426318/206545793-8515cdf8-654d-49c2-9893-6a96f1dd2aba.png)

3. Then we add a [Post-build](https://learn.microsoft.com/en-us/visualstudio/ide/how-to-specify-build-events-csharp?view=vs-2022) event to copy the compiled assembly DLL to the Unity asset folder (because we have to compile both in VS and Unity):

![image](https://user-images.githubusercontent.com/72426318/206546726-b1c86327-fccc-4a09-9ba3-c3caeccaaed3.png)

### _The consequence of this improvement is that now:_
* **The Unity-generated VS solution and projects will now correctly reference your external projects** _(once you've added their information to the scripts.)_
* **Unity will use the newly compiled version after a VS build (thanks to the [Post-build Event](https://learn.microsoft.com/en-us/visualstudio/ide/how-to-specify-build-events-csharp?view=vs-2022)).**
* **You can now refactor code across multiple projects at once and recompile with the single click of a button -> "Rebuild Solution", or with the key-command** _(Ctrl+Shift+B)._

***

### Improving The Situation (Part 3)

* _The last issue that was discovered (quite recently at the time of this writing), was that referencing Unity's dll's (e.g., UnityEngine.dll) directly from the expected installation location can potentially present major difficulties to a first-time Aurora developer in some instances._

* In the same manner that projects can be referenced in Visual Studio, dll's can be directly referenced as well. 

* _In Visual Studio the direct referencing of dll's will look similar to the following:_
![image](https://user-images.githubusercontent.com/72426318/206550077-5d6f55e6-5a43-4433-b89f-90d72eebc0b7.png)


It was discovered when attempting to setup our environment on a new PC that under certain _(currently unidentified)_ circumstances, a wave of errors could be produced.

![image](https://user-images.githubusercontent.com/72426318/206550814-5a51b5d9-b262-41de-894b-29bb2f2e83f7.png)


**To solve this problem, I chose to compile the required Unity dll's into a NuGet package which was then stored locally in the subsystems folder, and which would remain consistent across all computers.**

![image](https://user-images.githubusercontent.com/72426318/206552247-79d9f095-cdb1-42d0-98bf-58730c36b141.png)

![image](https://user-images.githubusercontent.com/72426318/206552012-81d97a29-d457-4df9-ad6f-d49eebcf0693.png)

A nice feature of this solution is that, since I added a [NuGet.config File](https://github.com/mbmartin44/Aurora-2022/blob/main/UnityProject/NuGet.Config) to the subsystems folder to specify `..\Aurora-2022-2\UnityProject\Subsystems\UnityPackage` as a [Private NuGet Feed](https://learn.microsoft.com/en-us/nuget/hosting-packages/overview), any packages added to the folder shown below (as written in the NuGet.config file), will automatically appear in Visual Studio's NuGet package manager UI.

![image](https://user-images.githubusercontent.com/72426318/206552772-5dcbf8ec-28f8-491c-a6bf-cea47292b39f.png)

![image](https://user-images.githubusercontent.com/72426318/206552491-8c373fc1-86dd-4c34-a8ca-7d17cbcf1eb6.png)


### **NOTE: To Navigate to the NuGet Package Manager of an individual project in VS-2019, please see the image below:**
![image](https://user-images.githubusercontent.com/72426318/206554029-89030486-5337-471a-a216-14155c99199d.png)

### **Packages can also be installed at a** _solution-wide scope_ **by navigating to the menu shown below:**
![image](https://user-images.githubusercontent.com/72426318/206554802-617f9158-1134-4545-9655-02172d9282e6.png)
 












