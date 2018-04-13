**Use Case Diagram**
***
![](https://i.imgur.com/D9kaFEe.png)

**Use case -----> Description**
***
_**Users**_
* **Single File Scan** ----> A _user _can select a file from windows file explorer to scan for viruses
* **Scan Machine** -----> A _user_ can scan the  entire file system on the machine for viruses
* **Add Details** -----> A _user_ can add details of a virus they found that was not on the known virus list
* **Notify Users** ---->  A _user_ can notify other users if they are hit by an unknown virus
* **Webcam Log Check** ----> A _user_ can check the webcam log to view recent activity
* **Toggle Keylogger Protection** ---->  A _user_ can toggle whether keyboard protection is enabled or disabled

_**Admin Users**_
* **Raise User Privileges** ----> An _admin user_ can raise a _user_ to administrator status
* **Add Virus ID** ----> An _admin user_ can add a virus ID to the virus list
* **Remove Virus ID** ----> An _admin user_ can remove a virus ID from the virus list
* **View Virus List** ----> An _admin user_ can view the list of MD5 hashes and their associated virus