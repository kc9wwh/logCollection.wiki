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
   * Configure Scope
   * Configure Self Service tab *optional*

![alt text](https://kc9wwh-media.s3.us-east-2.amazonaws.com/logCollection/media/CreatePolicy.gif "Create a Policy")

5. Test & Enjoy!

![alt text](https://kc9wwh-media.s3.us-east-2.amazonaws.com/logCollection/media/AddScriptToJamf.gif "Test & Enjoy")

*If you'd like to use encrypted strings for the jamfProPass variable, [click here]().