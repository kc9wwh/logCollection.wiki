This guide will provide step-by-step instructions for configuring the logCollection-encStrings.sh in Jamf Pro using Script Parameters along with [Encrypted Strings](https://github.com/jamf/Encrypted-Script-Parameters) via a Self Service Policy.

1. Download the Latest Version [here](https://github.com/kc9wwh/logCollection/blob/master/logCollection-encStrings.sh)
2. Add Script to Jamf Pro
   * Create New Script
   * Assign Name
   * Assign Category
   * Configure Script Parameter Labels

![Add Script to Jamf Pro](https://kc9wwh-media.s3.us-east-2.amazonaws.com/logCollection/media/AddScriptToJamf-Enc.gif "Add Script to Jamf Pro")

3. Generate Encrypted String
   * Open your Internet Browser and [go here](https://github.com/jamf/Encrypted-Script-Parameters/blob/master/EncryptedStrings_Bash.sh)
   * Copy Lines 8-16
   * Launch Terminal
   * Paste copied lines from above and hit `enter`
   * Enter the following command: `GenerateEncryptedString "yourPasswordHere"`
   * Leave Terminal Open

![Add Script to Jamf Pro](https://kc9wwh-media.s3.us-east-2.amazonaws.com/logCollection/media/GenerateEncryptedStrings.gif "Add Script to Jamf Pro")

4. Create a Policy
   * Assign Policy Name
   * Select Trigger & Frequency
   * Remove Restart Payload *optional*
   * Attach Script
   * Configure Script Parameters
      * Jamf Pro URL: _https://instanceName.jamfcloud.com_
      * Jamf Pro User: _A Jamf Pro user with [the necessary privileges](https://github.com/kc9wwh/logCollection/wiki/FAQ's#what-permissions-are-required-for-the-api-user)_
      * Jamf Pro Pass (Encrypted): _The encrypted string generated for the above user in step #3_
      * Log Files: _Unix path to log files you want collected_
         * Recommended: _/private/var/log/install.log* /private/var/log/jamf.log /private/var/log/system.log*_
         * Tips
            * Separate multiple log files with a space
            * Add an `*` to the end to capture rolled over logs
      * Salt: _This is the salt you generated above in step #3_
      * Passphrase: _This is the passphrase you generated above in step #3_
   * Configure Scope
   * Configure Self Service tab *optional*

![Create Policy in Jamf Pro](https://kc9wwh-media.s3.us-east-2.amazonaws.com/logCollection/media/CreatePolicyEnc.gif "Create Policy in Jamf Pro")

Thats it!
