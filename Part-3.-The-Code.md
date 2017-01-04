We've already installed the Initial State Node SDK, so all we need to do is add it to our code!

Here is a modified version of the button_test.js script we used earlier (also found [here](https://github.com/initialstate/silent-doorbell/blob/master/doorbell.js)):
```javascript
var dash_button = require('node-dash-button'),
    dash = dash_button('xx:xx:xx:xx:xx:xx'), //REPLACE WITH YOUR ADDRESS
    exec = require('child_process').exec;

var IS = require('initial-state');
var bucket = IS.bucket('Doorbell', 'YOUR_ACCESS_KEY');

dash.on('detected', function() {
    console.log('Button pushed!');
    bucket.push('Front Door','Someone is Here!');
});
```

Copy-paste this script into a new file (still inside of the node-dash-button directory):
```
sudo nano doorbell.js
```

You'll notice that on lines 5 and 6 we include the Initial State module and provide our bucket parameters. _You need to put your unique Access Key from before on line 6._

Line 10 is where we actually send data to Initial State. In this case, I've named my bucket "Doorbell" and am streaming "Someone is Here!" at my front door. If you have multiple Dash buttons, you can send them all to the bucket "Doorbell" but name them according to their location (i.e. "Garage Door", "Bedroom", etc.).

Save the script with Ctl-x, y.

To test your script, run ```sudo node doorbell.js```. When you press your button, you should be able to go to your Initial State page and see a new bucket named "Doorbell" in the sidebar. 

<p align="center">
<img width="50%" alt="screen shot 2017-01-04 at 10 57 50 am" src="https://cloud.githubusercontent.com/assets/10930201/21651032/ab422cfa-d26c-11e6-98e0-e64dbb7d34ba.png"></p>

Now let's add a trigger!

[<< Part 3: Initial State](Part-3.-Initial-State) - [Part 4: Your Personal Dashboard and Notifications >>](Part-4.-Your-Personal-Dashboard-and-Notifications)