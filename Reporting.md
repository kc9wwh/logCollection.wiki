## Why?
First, it is **strongly** recommended that you **delete** these log files after downloading them. However, we also understand that we are all humans and things get missed. With that said, you can use the following Extension Attribute to determine the number of attachments for each computer record. In this case, we'll also configure a smart group to look for any devices with greater than 0 attachments. 

## Create the Extension Attribute
1. In Jamf Pro, go to **Settings** > **Computer Management** > **Extension Attributes**
2. Create the Extension Attribute
   * Click **New**
   * Enter a **Display Name** such as _File Attachments_
   * Enter a **Description** such as _Reports on the number of file attachments attached to each device record_
   * Select a **Data Type** of _Integer_
   * Select your preferred **Inventory Display** option
   * Select a **Input Type** of _Script_
   * Copy and paste the script from [here](https://github.com/kc9wwh/logCollection/blob/master/EA-NumAttachments.sh)
   * Update variables on `Lines 3-5`
   * Click **Save**
3. Done!

![Create Extension Attribute](https://kc9wwh-media.s3.us-east-2.amazonaws.com/logCollection/media/CreateExtensionAttribute.gif)

**Please note:** This EA does require the use of the API and as we can not configure Encrypted Strings for EA's without also embedding those pieces in the EA, this example is in plain text. However you can checkout our [FAQ section](https://github.com/kc9wwh/logCollection/wiki/FAQ's) for also encrypting your variables using [base64](https://github.com/kc9wwh/logCollection/wiki/FAQ's#base64-encodedecode).

## Smart Group Criteria
Now that we have our extension attribute setup. We'll need to give it time to run, but we can also get our Smart Group setup to identify computers that have attachments using the below criteria.

| And/Or | Criteria | Operator | Value |
| :---: | :---: | :---: | :---: |
|   | File Attachments | more than | 0 |

**Pro Tip:** Use email notifications for changes to smart group membership to know when a log file has been uploaded!

_If you are an organization that uses attachments for other things, such as an acceptance policy, purchase orders, etc. you can increase the number here to remove those from reporting._