![](https://kc9wwh-media.s3.us-east-2.amazonaws.com/logCollection/media/logCollection_Banner-sm.png)

## Welcome to the logCollection Wiki!

**WARNING:** Do not set this policy as ongoing at recurring check-in or scope to all devices unless you have this configured as a Self Service policy. Doing so will make your Jamf Pro environment come down crying.

**Please Note:** Once you've downloaded the compressed logs from Jamf Pro, you should **delete** them from the inventory record. These attachments live in the database and as always, we want to keep the database as lean and clean as possible.

***

logCollection is a single script you can upload into Jamf Pro and use via Self Service or silently with a policy behind the scenes! It requires absolutely zero user-interaction. Just follow the quick steps below and you'll be up and running in no time!

1. Download the Latest Version
   * [logCollection.sh](https://github.com/kc9wwh/logCollection/blob/master/logCollection.sh)
   * [logCollection.sh w/ EncryptedStrings built-in](https://github.com/kc9wwh/logCollection/blob/master/logCollection-encStrings.sh)
2. Upload to Jamf Pro
3. Create a Policy
   * Attach Script
   * Configure Script Parameters
   * Configure Self Service tab *optional*

Thats it! Just test and enjoy. If you are looking for detailed step-by-step instructions, start with [General Setup](https://github.com/kc9wwh/logCollection/wiki/General-Configuration) on the right-hand side.
