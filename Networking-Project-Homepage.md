# General Setup Guide
To use the networking subsystem two things are needed. A functioning android phone with cellular service and a service email to send out messages from. The email that sends out the messages must be defined in MailPackage to work properly.

**_Using:_**

To generally use the networking subsystem you must first create a ContactPackage or several ContactPackages. Then add them to a list of ContactPackages. The list of ContactsPackages and a detect boolean can then be fed into a static instance of NetOut such as NetOut.SignalWatch(List\<ContactsPackage\> people, bool detect).

For example, look to MainExample.cs
# Class Breakdown
## ContactsPackage.cs
ContactsPackage is a serializable class containing the contact information of a single person. This class is made public such that NetOut and sub-classes can retrieve the information required to send a message. This class has two constructors defined, a default and a constructor taking a string name, string phone, and string address. This constructor will take those inputs and automatically define the class variables of the same name.

## ContactsList.cs
ContactsList is a serializable class containing a list of ContactsPackage. The class serves as an intermediate transfer unit to simplify importing and exporting ContactsPackages.

## ContactsIO.cs
ContactsIO is a Unity MonoBehaviour compliant class that serves as the primary interface for saving and loading a ContactsList. Their are two constructors, a default and a constructor taking a ContactsList as an input. The default constructor is meant to be used when contacts need to be loaded. The constructor taking a ContactsList as an input is used during exporting of a ConactsList.

**_Functions_**

void SaveContacts()		[Lines 50 – 76]

SaveContacts is a function that takes the serializable internal temporary list, converts it to json file format and saves. It first checks to see if the file and directory where contacts should be saved exists and will create them if absent.

ContactsList LoadContacts()		[Lines 78 – 108]

LoadContacts is a function that returns a ContactsList. The ContactsList returned is a list of previously saved ContactsPackages. The function will first check if the directory and file exists. If they do not exist the function will return a null ContactsList.

## MailPackage.cs
MailPackage.cs is the primary class used for sending emails out. This class utilizes System.Net.Mail to create an internal SMTP client and relay an outgoing email to a host server. [This class will function for Android and future iOS development]

**_Functions_**

static void SendMail(ContactsPackage too, Attachment atach)		[Lines 29 – 66]

SendMail(…) is a function that can take an individual ContactsPackage and an attachment. It then creates a SmtpClient instance using the predefined email attributes which will send off a MailMessage with the corresponding attachment.

static void SendMail(ContactsPackage too)		[Lines 70 – 107]

SendMail(…) is a function that can take an individual ContactsPackage. It then creates a SmtpClient instance using the predefined email attributes which will send off a MailMessage without an attachment.

## TextDriver.cs
TextDriver is a Unity MonoBehaviour compliant class. This class serves as the primary class for sending SMS messages out. It accomplishes this by invoking native Android system calls to directly send an SMS message from the users phone. [This class is meant to be used only on android]

_**Functions**_

void Send(ContactsPackage person)		[Lines 30 – 43]

Send(…) is the starter function of a three-part sequence. This function takes a ContactsPackage input and will set the internal current ContactsPackage to the received version. It also will check if the currently running platform is Android and proceed to launch RunAndroidUiThread().

void RunAndroidUiThread()		[Lines 45 – 50]

RunAndroidUiThread is an intermediate function that locks onto the currently running Unity Player and retrieves the currentActivity information. It then proceeds to call SendProcess on the condition to run on the Java UI thread.

void SendProcess()		[Lines 52 – 70]

SendProcess is the primary function that sends out an SMS message. It first gets the context from the running Unity Player then retrieves the phone number specified by the temporary contact. The message to be sent is also defined here. It then proceeds to create an AndroidJavaClass of the SMS Manager class utilized by the Android OS. It then creates an object of this class then calls the function sendTextMessage utilized by the Android SMS Manager and passes the body along with the destination number to send a message.

## NetOut.cs
NetOut is the primary interface class for sending emails and SMS messages using a defined list of ContactsPackages.

_**Functions**_

static async void SignalWatch(List<ContactsPackage> people, bool detect)

SignalWatch is the primary function used to send out emails and SMS messages. This function is an async function that will launch a separate thread from the main thread to help optimization and performance. The function takes a list of ContactsPackage and a boolean. If the boolean is true then the function will automatically iterate through the list of contacts and send emails and/or messages to the respective parties.
[All other SignalWatch functions are overloaded to account for different variables. Mainly that being the use of an attachment or not and the input of a list of ContactsPackages]