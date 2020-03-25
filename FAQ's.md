## What permissions are required for the api user?

**Jamf Pro Server Objects**

| Privilege | Create | Read | Update | Delete |
| :---: | :---: | :---: | :---: | :---: |
| Computers | X | X |   |   |

> **PI-008067** has been opened with Jamf Support regarding the need for the `Create` permission on _Computers_. It makes sense to have the `Update` permission on _Computers_ as well as the `Create` permission for _File Attachments_, but this is currently not the case. If you are using this workflow, I ask that you please email support@jamf.com to build the number of cases attached to this and show the severity of the issue.

## Base64 Encode/Decode
Although, not as secure as Encrypted Strings, there are still some times where you will want to use this option, such as where credentials need to be included in an Extension Attribute! Below are example on how to _encode_ and _decode_ credentials for use with base64.

**Encode Credentials**
```
josh.roskos@MarvinsDepressedMBP:~$ echo "jamf1234" | base64
amFtZjEyMzQK
```

**Decode Credentials**
```
josh.roskos@MarvinsDepressedMBP:~$ echo "amFtZjEyMzQK" | base64 -d
jamf1234
```
or
```
josh.roskos@MarvinsDepressedMBP:~$ jamfProPass="amFtZjEyMzQK"
josh.roskos@MarvinsDepressedMBP:~$ jamfProPass=$(echo "$jamfProPass" | base64 -d)
josh.roskos@MarvinsDepressedMBP:~$ echo $jamfProPass
jamf1234
```
