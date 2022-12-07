# Getting started with Aurora 2022 development

_Setting up a proper environment for Unity/Android development can be tricky._

_If you intend to work with our repository, make certain to follow these instructions carefully,_
_as Unity can produce an endless slew of errors & problems that may not necessarily have an easily found solution._

## Prequisites

Before we begin, let's get the prerequisites out of the way:

* `Windows 10+ Operating System`
* `BrainBit Headband`
* `Android Smartphone`

_If you meet these requirements, then you're ready to continue on with this tutorial!_


## Installing the Necessary Software

_For the tech savvy among you, I will start by listing the software we will be installing,_
_but it is highly recommended to read through these instructions carefully!_

* `Unity 2019.4.22f1`
* `Visual Studio 2019 Community Edition (Professional Edition should work but testing has not been done.)`

## **Step 0:** _Downloading & Installing Unity Hub_

_Unity Hub serves as the central hub for Unity development across all versions of Unity._ 

**Using this application as your base of operations, you can:**
* Install Unity individual editors (multiple editor versions can be used on a per-project basis.)
* Open Unity projects in the selected Unity IDE version
* Uninstall Unity editors

**To download & install Unity Hub, perform the following steps:**
* [Unity Download Page](https://unity.com/download)
1.      Follow the link given above to the Unity Hub downloader page:

2.      Once you have gotten to the page, select the "Windows" download button.
![image](https://user-images.githubusercontent.com/72426318/206297384-c55e4ae4-d917-47ad-b48e-61baa8e33fab.png)

_This will cause an executable called "UnityHubSetup.exe" to be downloaded to your computer._

![image](https://user-images.githubusercontent.com/72426318/206298556-edf2c062-e274-475e-aa3d-4856a106f8d8.png)


3.      Run this executable and choose the default installation path for most reliable results.
4.      Once you have installed Unity Hub, open the application to verify that it was correctly installed with no problems.

**>>>> At this point, you should be ready to move to step 1!**


## **Step 1:** _Downloading & Installing Unity 2019.4.22f1_

_To install Unity, please follow this download link to the Unity download archives, and then perform the subsequent steps shown below._
* _[Unity Downloadable Archives](https://unity.com/releases/editor/archive)_

### Steps:

1.     First, select the Unity 2019.X tab as shown below:
![image](https://user-images.githubusercontent.com/72426318/206051121-2e32ef16-bcd6-4c9f-a75c-8951e282b9cf.png)

2.     Then, once this tab has been selected, scroll down to the Unity 2019.4.22 entry in the list:
![image](https://user-images.githubusercontent.com/72426318/206292418-7167b115-591b-4589-a2a0-91fa126bad41.png)

At this point, if you've been following along with the tutorial then you should already have Unity Hub installed on your computer.

3.     Select the "Unity Hub" box highlighted in blue. 
       Selecting this option will cause the Unity download and installation steps to be performed by the Unity Hub application.
       * NOTE: Utilizing Unity Hub for installation greatly simplifies the process as compared to performing the steps manually. 

![image](https://user-images.githubusercontent.com/72426318/206292825-bce4a99c-22ab-4f65-8651-82a637feb276.png)

4.     Once you have made this selection, the Unity Hub application should automatically open and provide installation options.
       At this point, it is crucial to select the correct modules for installation. 

**IMPORTANT NOTES:**
* `ENSURE TO SELECT THE MODULES FOR ANDROID SUPPORT (SHOWN BELOW), AS AURORA IS INTENDED TO TARGET ANDROID DEVICES.`

* `THIS INCLUDES THE ANDROID SDK AND NDK, AS WELL AS OPENJDK.`

* `Installing these will help Unity auto-detect them, making your life much simpler in the long-run.`

![image](https://user-images.githubusercontent.com/72426318/206293821-cb53be1d-4252-4aeb-8787-d2b57d13d443.png)

**NOTE:** _You may wish to install windows build support if you also intend to develop a desktop application._

**>>>> At this point, you should be ready to move to step 2!!**

## Setting up Aurora in Unity
_Assuming that all of the previous instructed were followed, you should now be ready to open Aurora 2022 in Unity 2019.4.22f1 for the first time!_

**Here are the steps to correctly doing so:**

 1.     In Unity Hub, select the "Projects" tab on the left, and then "Open" at the top right, as shown below:
![image](https://user-images.githubusercontent.com/72426318/206300488-a8aad93e-32a6-43cb-8e68-00ed04a43395.png)
![image](https://user-images.githubusercontent.com/72426318/206301639-48bdd38d-5e83-48f7-8fc3-be666c864d32.png)


