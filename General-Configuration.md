This guide will provide step-by-step instructions for configuring the logCollection.sh in Jamf Pro using Script Parameters via a Self Service Policy.

1. Download the Latest Version [here](https://github.com/kc9wwh/logCollection/blob/master/logCollection.sh)
2. Add Script to Jamf Pro
   * Create New Script
   * Assign Name
   * Assign Category
   * Configure Script Parameter Labels

![alt text](https://kc9wwh-media.s3.us-east-2.amazonaws.com/logCollection/media/AddScriptToJamf.gif "Add Script to Jamf Pro")

3. Create a Policy
   * Assign Policy Name
   * Select Trigger & Frequency
   * Remove Restart Payload *optional*
   * Attach Script
   * Configure Script Parameters
      * Jamf Pro URL: _https://instanceName.jamfcloud.com_
      * Jamf Pro User: _A Jamf Pro user with [the necessary privileges](https://github.com/kc9wwh/logCollection/wiki/FAQ's#what-permissions-are-required-for-the-api-user)_
      * Jamf Pro Pass: _The password for the above user_
      * Log Files: _Unix path to log files you want collected_
         * Recommended: _/private/var/log/install.log* /private/var/log/jamf.log /private/var/log/system.log*_
         * Tips
            * Separate multiple log files with a space
            * Add an `*` to the end to capture rolled over logs
   * Configure Scope
   * Configure Self Service tab *optional*

![alt text](https://kc9wwh-media.s3.us-east-2.amazonaws.com/logCollection/media/CreatePolicy.gif "Create a Policy")

5. Test & Enjoy!

*If you'd like to use encrypted strings for the jamfProPass variable, [click here](https://github.com/kc9wwh/logCollection/wiki/Using-Encrypted-Strings).*