## Step 1: Install Node JS
To find (and subsequently use) your Dash button's hardware address, we need to use [Node JS](https://nodejs.org/en/). This can be installed on _any_ computer - Mac, Linux (Raspberry Pi), or Windows. 

Our final project hinges on having a computer that's connected to the same network our button is running an uninterrupted Node script, so keep that in mind when choosing your device. An at-home desktop or Raspberry Pi would be perfect.

I choose to use a Pi 3, but a Pi Zero with a WiFi dongle would work too!

To install Node JS on your computer, follow the appropriate instructions:
* [Raspberry Pi](https://blog.wia.io/installing-node-js-on-a-raspberry-pi-3)
* [Mac OS](http://blog.teamtreehouse.com/install-node-js-npm-mac)
* [Windows](http://blog.teamtreehouse.com/install-node-js-npm-windows)

## Step 2: Install Node-Dash-Button
Alex Horton wrote a fantastic module just for what we're trying to do called [node-dash-button](https://github.com/hortinstein/node-dash-button). We need to install it, along with the node package manager (npm) and libpcap (enter these commands in the command line):
```
sudo apt-get install npm
sudo apt-get install libpcap-dev
npm install node-dash-button
```
>Note: "sudo" may not be necessary if you're installing on something other than a Pi - it's always good to try without it first. If you get a permissions error on install, then you need to use it.

## Step 3: Find the Address
We've found a simple way to find your dash button address.

First, hold down the button on your dash button for about 5 seconds until the LED begins to slowly strobe blue. On your phone, open your wifi settings and find the 'Amazon Configure Me' wifi. Once connected to this, open your web browser and go to 'http://192.168.0.1'. 

<img width="50%" src="https://user-images.githubusercontent.com/43038812/49246511-b632c200-f3da-11e8-9f8b-8c0d21b4a2f1.jpg">

The address that we're looking for is MAC address and will look like "ab:64:be:8b:ce:82".

## Step 4: Testing Button Presses
You can confirm that you found the correct address by writing a simple script to print a message every time the button is pressed.

Create a new script inside of the node-dash-button directory (where you should still be after scanning for the button's address):
```
sudo nano button_test.js
```

And copy-paste the following into the file:
```javascript
var dash_button = require('node-dash-button'),
    dash = dash_button('xx:xx:xx:xx:xx:xx'), //REPLACE WITH YOUR ADDRESS
    exec = require('child_process').exec;

dash.on('detected', function() {
    console.log('Button pushed!');
});
```
Replace the x's on the second line with your newly found button address. Save the file with **Ctl-x, y**.

Start the script and press your button. You should see "Button pushed!" print out.
```
sudo node button_test.js
```

Now that we can detect button presses, we can trigger actions based on them!

[<< Part 1: Setting up the Dash Button](Part-1.-Setting-Up-the-Dash-Button) - [Part 3: Triggering an Alert on a Press >>](Part-3.-Triggering-an-Alert-on-a-Press)