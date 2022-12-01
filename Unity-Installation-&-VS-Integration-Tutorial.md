## Requirements for this tutorial:
* Visual Studio 2019 (Community/Professional)
* Windows OS

## Instructions

Step 1: Download unity Hub https://unity.com/download

Step 2: Download the correct version of Unity 2019.4.22f1 https://unity3d.com/get-unity/download/archive

Step 3: Go to Unity Hub. Click open project in the upper right-hand corner and choose the "UnityProject" folder that is on the GitHub. When it is pulled in, make sure the editor version is correct.

<img width="544" alt="Step2" src="https://user-images.githubusercontent.com/100623552/187075219-d5ca3700-ca01-4833-b3b1-c1d12e0f6cef.PNG">



Step 4: Go to File and under build settings. If it is not currently on Android, change to Android

<img width="644" alt="Step4" src="https://user-images.githubusercontent.com/100623552/187074373-a05db6fa-9ae4-4148-8ece-1c497912ba4e.PNG">

Step 5: To test click Build. The .apk file that you saved will need to be manually transferred to the Android phone.

Connecting Visual Studio 2019 with Unity https://docs.microsoft.com/en-us/visualstudio/gamedev/unity/get-started/getting-started-with-visual-studio-tools-for-unity?pivots=windows

Step 1: In unity, open select Edit and then the preferences tab. Under external tools, select Visual studio 2019 as the external script editor.

<img width="542" alt="Step5" src="https://user-images.githubusercontent.com/100623552/187074672-17fc91a8-887a-41b5-9acd-36e2095c9a9f.PNG">


Step 2: Open the visual studio installer. Under the workloads tab, check the box for game development with unity.

Step 3: Open the unity project again, under assets click open c# project. This will open the project in visual studio.

Step 4: Once the project is open in visual studio, right click on solution and click build all. This will attach the necessary dependencies to the unity project. (L1D2, EmailClientLib).

![image](https://user-images.githubusercontent.com/100623552/204167258-df57197d-e904-40c0-8008-df1b90e30905.png)

