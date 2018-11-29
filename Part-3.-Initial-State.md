Before we can use Initial State's triggers, we need to be able to stream from our computer or Pi to a nice dashboard that we can access from our laptop or mobile device.

### Step 1: Register for Initial State Account
Go to [https://api.init.st/auth/#/register/](https://api.init.st/auth/#/register/?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Silent%20Doorbell%20-%20%5BSU%5D%20-%20sign%20up) and create a new account.

### Step 2: Install the ISStreamer
Install the [Initial State SDK for NodeJS](https://github.com/initialstate/node-initial-state) onto your desktop/laptop/Raspberry Pi:

At a command prompt (don’t forget to SSH into your Pi first), run the following command:

```
cd /home/pi/node_modules/node-dash-button
sudo npm install initial-state
```

### Step 3: Creating a Test Script
To test the streamer, create a test file:
```
nano stream_test.js
```
And copy-paste the following (also found [here](https://github.com/initialstate/silent-doorbell/blob/master/stream_test.js)):
```
var IS = require('initial-state');
var bucket = IS.bucket('NodeJS SDK Example', 'YOUR_ACCESS_KEY_GOES_HERE');

// Push event to initial state
bucket.push('Demo State', 'active');

setTimeout(function () {

    // Push another event
    bucket.push('Demo State', 'inactive');

}, 1000);
```
Save the script with Ctl-x, y.

Before we can run this script, however, we need to add a unique **Access Key** to the second line.

### Step 4: Access Keys
On line 2, you will see a line that starts with `var bucket = IS.bucket(...`. This lines creates a new data bucket named “NodeJS SDK Example” and is associated with your account. This association happens because of the second parameter on that same line. Your Initial State account access key is a long series of letters and numbers. If you go to your Initial State account in your web browser, click on your username in the top right, then go to “my account”, you will find your access key at the bottom of the page under “Streaming Access Keys”.

<img width="816" alt="access key" src="https://user-images.githubusercontent.com/43038812/49249188-3825e980-f3e1-11e8-9cb1-321b163dccbf.png">

Every time you create a data stream, that access key will direct that data stream to your account (so don’t share your key with anyone).

### Step 5: Run the Example
Run the test script to make sure we can create a data stream to your Initial State account. Run the following:

```
node stream_test.js
```

### Step 6: Profit
Go back to your Initial State account in your web browser. A new data bucket called “NodeJS SDK Example” should have shown up on the left in your log shelf (you may have to refresh the page). Click on this bucket and then click on the Tiles icon to view the test data.

<img width="767" alt="screen shot 2018-11-29 at 2 29 14 pm" src="https://user-images.githubusercontent.com/43038812/49249936-2c3b2700-f3e3-11e8-9496-aa64db9fd307.png">

You are now ready to send your button presses to Initial State!

[<< Part 3: Triggering an Alert on a Press](Part-3.-Triggering-an-Alert-on-a-Press) - [Part 3: The Code >>](Part-3.-The-Code)