# General Setup Guide
To use the networking subsystem two things are needed. A functioning android phone with cellular service and a service email to send out messages from. The email that sends out the messages must be defined in MailPackage to work properly.

**_Using:_**

To generally use the networking subsystem you must first create a ContactPackage or several ContactPackages. Then add them into a list of of ContactPackages. The list of ContactsPackages and a detect boolean can then be fed into a static instance of NetOut such as NetOut.SignalWatch(List\<ContactsPackage\> people, bool detect).

For example look to MainExample.cs
# Class Breakdown
## ContactsPackage.cs
ContactsPackage is a serializable class containing the contact information of a single person. This class is made public such that NetOut and sub-classes can retrieve the information required to send a message. This class has two constructors defined, a default and a constructor taking a string name, string phone, and string address. This constructor will take those inputs and automatically define the class variables of the same name.

## ContactsList.cs
ContactsList is a serializable class containing a list of ContactsPackage. The class serves as an intermediate transfer unit to simplify importing and exporting ContactsPackages.

## ContactsIO.cs
