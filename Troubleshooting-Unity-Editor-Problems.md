
# Troubleshooting Problems Encountered in Unity 2019.4.22f1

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