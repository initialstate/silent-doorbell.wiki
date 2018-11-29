<p align="center">
<img width="625" alt="trigger" src="https://user-images.githubusercontent.com/43038812/49256840-f3f11400-f3f5-11e8-9547-9bf3cad3e824.png">## 

"[Triggers](https://support.initialstate.com/hc/en-us/articles/360002992631-Getting-Started-with-Triggers-Step-By-Step-Test-?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Silent%20Doorbell%20-%20%5BFUS%5D%20-%20Trigger%20Support)" are Initial State's version of notifications. They're super easy to add. As you can see in the GIF above, just click "Settings" underneath the Doorbell bucket, and then click on the "Triggers" tab. 

You can select the signal you want to trigger off of from the dropdown list. Our bucket only has one - "Front Door" - so select that. Then pick the "Match" option and add the message you stream when your button is pressed - in this case "Someone is Here!"

Finally, add your phone number to receive SMS messages. You may need to enter a verification code sent to your phone the first time you use that number.

**Make sure that you press the "+" sign next to your phone number or the trigger won't be created.**

Click "Done" at the bottom of the Triggers tab to save your trigger.

Now you're ready to receive text alerts! Press your button (while the doorbell.js script is running). You should get a text in 8 seconds or less!

<p align="center"><img width="60%" alt="doorbelltext" src="https://cloud.githubusercontent.com/assets/10930201/21697445/08add538-d358-11e6-8bba-19bd066272b6.png"></p>

Your silent doorbell is ready to go! If you want to make sure that your script restarts on a power outage, keep reading. I'll also go over adding emojis to your bucket and signal names!

[<< Part 3: The Code](Part-3.-The-Code) - [Bonus 1: Changing Signal and Bucket Names >>](Bonus-1.-Changing-Signal-and-Bucket-Names)