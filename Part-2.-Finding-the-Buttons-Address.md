##Step 1: Install Node JS
To find (and subsequently use) your Dash button's hardware address, we need to use [Node JS](https://nodejs.org/en/). This can be installed on _any_ computer - Mac, Linux (Raspberry Pi), or Windows. 

Our final project hinges on having a computer that's connected to the same network our button is running an uninterrupted Node script, so keep that in mind when choosing your device. An at-home desktop or Raspberry Pi would be perfect.

I choose to use a Pi 3, but a Pi Zero with a WiFi dongle would work too!

To install Node JS on your computer, follow the appropriate instructions:
* [Raspberry Pi](https://learn.adafruit.com/node-embedded-development/installing-node-dot-js)
* [Mac OS](http://blog.teamtreehouse.com/install-node-js-npm-mac)
* [Windows](http://blog.teamtreehouse.com/install-node-js-npm-windows)

##Step 2: Install Node-Dash-Button
Someone somewhere wrote a module just for what we're trying to do called [node-dash-button](https://github.com/hortinstein/node-dash-button). We need to install it, along with the node package manager (npm) and libpcap (enter these commands in the command line):
```
sudo apt-get install npm
sudo apt-get install libpcap-dev
npm install node-dash-button
```
>Note: "sudo" may not be necessary if you're installing on something other than a Pi - it's always good to try without it first. If you get a permissions error on install, then you need to use it.

##Step 3: Find the Address



[<< Part 1: Setting up the Dash Button](Part-1.-Setting-Up-the-Dash-Button) - [Part 3: Triggering an Alert on a Press >>](Part-3.-Triggering-an-Alert-on-a-Press)