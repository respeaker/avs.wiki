Using voice to control physical objects is cool. Asking Alexa to turn on a Philips Hue bulb is easy. What about controlling a DIY objects? With Wio Link and IFTTT, controlling a DIY objects with voice can be easy too.

In this guide, We will build an object with a relay and a Wio Link, and control it with Alexa by saying "Alexa, trigger my relay".

### 1. Prepare the hardware
All we need are:

+ [Grove Relay](https://www.seeedstudio.com/Grove-Relay-p-769.html)
+ [Wio Link](https://www.seeedstudio.com/Wio-Link-p-2604.html) or [Wio Node](https://www.seeedstudio.com/Wio-Node-p-2637.html)
+ A USB Micro A cable

Then connect the relay to the Digital0 port of the Wio Link and power on the Wio Link.

### 2. Setup Wio Link on the Wio app
1. Go to the app store, search wio and download the app
2. Sign up or login the Wio app
3. Setup the Wio Link and the relay on the Wio app

   ![wio](https://user-images.githubusercontent.com/948283/41144158-8a3b84be-6b2e-11e8-816d-33e5814eb9d3.jpg)

### 3. Connect Wio Link to Alexa through IFTTT
1. Go to the IFTTT app or [the IFTTT website](https://ifttt.com/)
2. Connect [Amazon Alexa service](https://ifttt.com/amazon_alexa) and [Seeed Wio service](https://ifttt.com/seeed_wio)
3. Add a new Applet

   a. In the "My Applets" tab, click "+" add a new Applet

   ![new_applet](https://user-images.githubusercontent.com/948283/41144645-2cc01082-6b30-11e8-88fa-8a82e1f6cd4a.jpg)

   b. Select Amazon Alexa as the trigger

   ![alexa_trigger](https://user-images.githubusercontent.com/948283/41144686-52f2d99c-6b30-11e8-823f-011805cb311a.jpg)

   c. Select Seeed Wio as the action

   ![wio_action](https://user-images.githubusercontent.com/948283/41144721-6726b208-6b30-11e8-9519-8d857a54a63c.jpg)

   d. Done

   ![applet](https://user-images.githubusercontent.com/948283/41144738-7197aa9e-6b30-11e8-9a01-85ac3c0d5412.jpg)

### 4. Using Amazon Echo or build your own Echo-like device to the relay
After connecting your Alexa and Wio Link through IFTTT, we can just use a Echo device which is configured with your Amazon Alexa account to control the relay. Just say "Alexa, trigger my relay" and your relay will be toggled.

If your don't have have a Echo device, you can just make a Echo-like device with [the avs python library](https://github.com/respeaker/avs)

