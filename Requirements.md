**Requirements and Goals for AVSoftware**
***


___**Requirements**___

**Functional**
* Users can scan entire machine for known malicious files.
* Users can scan single files for known malicious files.
* Users can enable/disable real time protection that scans any downloaded files for viruses.
* Users can enable/disable protection against keyloggers.
* Users can check the log of webcam activity over a certain period of time.
* Users can add descriptions of viruses they have encountered that are not known.
* Admins can add/remove known virus MD5 hashes from the list that will be scanned for.
* Admins can give/take away admin privileges to a regular user.

**Non-Functional**
* Users can navigate easily through a simple UI. --- All use cases.
* Users can enable or disable certain features as they wish. --- All use cases.
* Users will receive a notification if malicious behavior is encountered. --- Real-time Protection.

**Security**
* Only user admin has the ability to add/remove from list of known viruses. --- Real-time Protection & Single File Scan.
* Downloaded files will be stored in an isolated partition until deemed safe. --- Real-time Protection
* Keylogger protection will encrypt inputs and decrypt them for safe applications. --- Enable Keylogger Protection
* Webcam activity is silently logged. --- Webcam Log Check.


___**Goals**___

**Business Goals**
* BUS-USE || Provide easy to use anti-virus software that gives insight into how it works
* BUS-LRN || Develop our team's skills and knowledge in windows security and anti-virus technology