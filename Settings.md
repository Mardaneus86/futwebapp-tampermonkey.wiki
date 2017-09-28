In the Settings you can change settings that are used by other scripts.

## IFTTT Maker Key
This key is used to report actions of the scripts to the IFTTT (If This Then That) platform. 

For example, the script to remove sold items can report the sales price and profit to the platform. The resulting action can write the values to a Google Spreadsheet.

You can create an account on https://ifttt.com. Once you have an account, you can create a "New Applet" and choose  "Webhooks" as the service. On the following screen, you can choose a Trigger. The trigger is "Receive a web request". The trigger field "Event Name" depends on the exacts script that is run (check the wiki of each script for the Event Name that is used). At the next screen, click on "That", and connect the service you want (Google Drive for example).