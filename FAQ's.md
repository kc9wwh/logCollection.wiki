## What permissions are required for the api user?

**Jamf Pro Server Objects**

| Privilege | Create | Read | Update | Delete |
| :---: | :---: | :---: | :---: | :---: |
| Computers | X | X |   |   |

> **PI-008067** has been opened with Jamf Support regarding the need for the `Create` permission on _Computers_. It makes sense to have the `Update` permission on _Computers_ as well as the `Create` permission for _File Attachments_, but this is currently not the case. If you are using this workflow, I ask that you please email support@jamf.com to build the number of cases attached to this and show the severity of the issue.