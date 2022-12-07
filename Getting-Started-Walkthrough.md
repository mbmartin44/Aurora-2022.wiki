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

## **Step 1:** _Downloading & Installing Unity 2019.4.22f1_

_To install Unity, please follow this download link to the Unity download archives, and then perform the subsequent steps shown below._
* _[Unity Downloadable Archives](https://unity.com/releases/editor/archive)_

1.     First, select the Unity 2019.X tab as shown below:
![image](https://user-images.githubusercontent.com/72426318/206051121-2e32ef16-bcd6-4c9f-a75c-8951e282b9cf.png)

2.     Then, once this tab has been selected, scroll down to the Unity 2019.4.22 entry in the list:
![image](https://user-images.githubusercontent.com/72426318/206292418-7167b115-591b-4589-a2a0-91fa126bad41.png)

At this point, if you've been following along with the tutorial then you should already have Unity Hub installed on your computer.

3.     Select the "Unity Hub" box highlighted in blue. 
       Selecting this option will cause the Unity download and installation steps to be performed by the Unity Hub application.
`* NOTE: Utilizing Unity Hub for installation greatly simplifies the process as compared to performing the steps manually. `

![image](https://user-images.githubusercontent.com/72426318/206292825-bce4a99c-22ab-4f65-8651-82a637feb276.png)

4.     Once you have made this selection, the Unity Hub application should automatically open and provide installation options.
       At this point, it is crucial to select the correct modules for installation. 
       > Android Build Support 
            >>  Android SDK & NDK Tools
            >>  OpenJDK
       > Microsoft Visual Studio 2019 Community Edition

**IMPORTANT NOTES:**
* `ENSURE TO SELECT THE CORRECT MODULES FOR ANDROID SUPPORT (SHOWN ABOVE & BELOW), AS AURORA IS INTENDED TO TARGET ANDROID DEVICES.`   
* `Installing these will help Unity auto-detect them, making your life much simpler in the long-run.`

![image](https://user-images.githubusercontent.com/72426318/206293821-cb53be1d-4252-4aeb-8787-d2b57d13d443.png)

![image](https://user-images.githubusercontent.com/72426318/206304325-6ec76275-de0d-4577-bce4-856ad1825246.png)

**NOTE:** _You may wish to install windows build support if you also intend to develop a desktop application._

*        Before moving on to step 2, verify that the download and installation were successful by opening doing the following.

`1       Open the Unity 2019.4.22f1 application.`            
`2       Go to the "Preferences" menu by selecting the options shown below:`

![image](https://user-images.githubusercontent.com/72426318/206310657-0f9005fe-088f-4dfb-b700-43a7f65a2c96.png)

`3       Select "External Tools" on the left-side menu of "Preferences" and make sure that the highlighted sections are set to use the tools installed with Unity by checking the relevant boxes.`

![image](https://user-images.githubusercontent.com/72426318/206310879-27b8d11b-7175-4057-b510-5a5e98feebc3.png)

## **Step 2:** _Setting Up Visual Studio 2019_

_If you already owned VS2019 Community Edition, or you correctly followed the instructions above to install VS2019 as a module of your Unity editor installation, then you can skip the next few steps._

### **Downloading & Installing VS2019 Community Edition (Individually)**

_To download & install VS2019 individually (not through Unity Hub), perform the following steps:_

1. [Download the Visual Studio Installer](https://learn.microsoft.com/en-us/visualstudio/install/install-visual-studio), or open it if already installed.
       
2. Select **Install**, or **Modify** if Visual Studio is already installed.

3. Select the **Workloads** tab, then select the Game development with Unity workload.

4. If Unity isn't already installed, select Unity Hub under Optional.

![image](https://user-images.githubusercontent.com/72426318/206318625-b9262fd7-d7f8-48c6-b274-8df910f548f9.png)

_When Visual Studio completes the installation process, you're ready to set up Unity._

### Configure Unity to use Visual Studio

_By default, Unity should already be configured to use Visual Studio or Visual Studio for Mac as a script editor. You can confirm this option or change the external script editor to a specific version of Visual Studio from the Unity Editor_

1. In the Unity Editor, select the **Edit** > **Preferences** menu.

2. On the left, select the **External Tools** tab.

![image](https://user-images.githubusercontent.com/72426318/206319341-6359730a-0f8f-4bd9-a096-42f983800113.png)

### _If Your VS2019 Installation isn't Available as Option_

_It's possible to select other versions of Visual Studio that are unlisted and installed in a custom directory._

1. Select **Browse**... from the dropdown list.
2. Navigate to the `Common7/IDE` directory inside your Visual Studio installation directory and select `devenv.exe`. Then select **Open**.
3. Since we are using Unity 2019, confirm that **Editor Attaching** is selected.
4. Close the **Preferences **dialog to complete the configuration process.

## **Step 3:** _Setting up the Aurora 2022 Unity Project_
_Assuming that all of the previous instructed were followed, you should now be ready to open Aurora 2022 in Unity 2019.4.22f1 for the first time!_

**Here are the steps to correctly doing so:**

 1.     In Unity Hub, select the "Projects" tab on the left, and then "Open" at the top right, as shown below:
![image](https://user-images.githubusercontent.com/72426318/206302725-b13b07dd-bcef-4d4a-a5d2-50ddbeb12873.png)

*** **It is important that when selecting the Aurora 2022 project, you must choose the UnityProject folder as your top-level directory.** 

![image](https://user-images.githubusercontent.com/72426318/206301639-48bdd38d-5e83-48f7-8fc3-be666c864d32.png)

_If you fail to correctly select the UnityProject folder, you will undoubtedly receive an error message from Unity._ 

* _Once you have selected the UnityProject folder of Aurora-2022 in Unity Hub, the project should open automatically for the first time._
* _If it fails to do so, simply select the open button next to the project._

**Now, with all of that done, since you're opening the folder in Unity for the first time, you will have to perform some manual settings changes.**

### Configuring Unity for Android Targets

3.     Once you've successfully opened the project in Unity, we will begin our editor configuration by switching our targeted platform to "Android."
       To do this, the perform the following steps:

` 3.1  - Select the "build settings" tab from the "file" drop-down menu at the top left of the editor's UI.`

![image](https://user-images.githubusercontent.com/72426318/206305936-202e4d29-8545-4ad2-a611-33a24b910ad5.png)

`3.2  - In this menu, you should see Android as an option under the "Platform" menu; make this selection and then click "Switch Platform."`

![image](https://user-images.githubusercontent.com/72426318/206308322-352dfae3-af68-4e50-9fc0-26b4e325f3a6.png)
 
'3.3.1  - Next, switch to the "Player Settings" menu.

![image](https://user-images.githubusercontent.com/72426318/206309615-b349bb4d-4464-404e-aa5b-fc10cbca06ef.png)

`3.3.2  - Make sure you have the Player Settings selected and that you are working the Android tab. `

![image](https://user-images.githubusercontent.com/72426318/206309912-45e0435e-cc42-4106-b264-80da0555650a.png)


_At this point, you should be ready to get started working with Aurora 2022._

_Congrats!_



# Trouble Shooting Problems Encountered in Unity 2019.4.22f1

## Missing Key (Needed by Gradle During Build)
### ``Problem Description``
> It has been discovered that due to an unknown cause, it possible to receive an error when the build process reaches the Gradle phase of the build. 

> This could potentially be due to a file corruption during installation, or it could be a problem with 
  the permissions of your computer's file system. 

### ``Best Known Solution:``

_To solve this, we found that you need only provide a custom key to Unity's KeyStore manger, which can be generated inside of Unity._

To generate this custom key, 
1.      Select "Project Settings", and then expand the "Publishing Settings" sub-menu, and click the "Keystore Manager" button.

![image](https://user-images.githubusercontent.com/72426318/206312716-e1acee0d-c46d-42dd-aac5-a41659701117.png)

2.      Select the Keystore button at the top left of the "Manager" window. In the drop-down menu, select "Create New" and then "In Dedicated Location."
        It's considered a good idea to keep your keys in a seperate and secure location.

![image](https://user-images.githubusercontent.com/72426318/206316236-4e250381-cf1c-42df-9846-f343390bdc56.png)

3.      Fill out the required information. This includes password & confirm-password, and an alias.       

<img width="323" alt="image" src="https://user-images.githubusercontent.com/72426318/206317441-faf0a983-dc09-413f-ba1f-94062ce0c7d2.png">

4.      Press the "Add Key" button shown at the bottom right of the image above.

**This issue should now be resolved. You can now attempt a new build targeting Android.** 

**If the issue is not resolved, you can request support in solving the problem by emailing the author at: mbmartin44@tntech.edu**