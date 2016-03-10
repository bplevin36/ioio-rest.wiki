##Basic Use
Before following the instructions here make sure you [set up IOIO-rest and your IOIO correctly](https://github.com/bplevin36/ioio-rest/wiki/IOIO_Setup).
###Finding the Correct Network IP
Once you've set up your IOIO correctly and connected your android device to the local network, you need to find the IP address you will use to address your android device. This can be found by going to the Settings -> WiFi menu on your device, tapping on the network you are connected to and looking under the "IP address" field.
###Finding the Correct Port Number
IOIO-rest uses port 8080 by default.
###Structure of Requests
You are now ready to issue HTTP requests to IOIO-rest and control your IOIO board from a browser connected to your local network. To issue a request, simply enter to following into your browser address bar:

    [IP Address]:[Port Number]/[Command (Including arguments)]

Below are listed each of the commands available. They roughly correspond to pin manipulation in the base IOIOLib.
Pin numbers must be integers between 1 and 46 or "led" (for the on-board LED).

###Digital I/O
You can learn more about digital I/O [here](https://github.com/ytai/ioio/wiki/Digital-IO) if you'd like more background.

To set a pin to a digital HIGH or LOW value, use the following command:

    /digitalout/[Pin Number]/[1 for HIGH, 0 for LOW]

To poll a pin for its digital input value and display the result in your browser window, use:

    /digitalin/[Pin Number]

###Analog Input
You can learn more about analog input [here](https://github.com/ytai/ioio/wiki/Analog-Input) if you'd like more background.

To poll a pin for its analog input value and display the result in your browser window, use:

    /analogin/[Pin Number]

###PWM Output
A PWM, or Pulse Width Modulation, signal is type of cyclical digital output. You can read
more about PWM [here](https://github.com/ytai/ioio/wiki/PWM-Output) if you are unfamiliar. 

Only certain pins can be used for PWM output: consult the table at the bottom of [this page](https://github.com/ytai/ioio/wiki/Getting-To-Know-The-Board). Also, the IOIO board only supports
the generation of 9 PWM signals at once.

To set up a PWM signal with a particular frequency, use:

    /pwmfreq/[Pin Number]/[freq (HZ)]

To set the duty cycle of an existing PWM signal on a particular pin, use:

    /pwmdc/[Pin Number]/[dc]

Where dc is a floating point value between 0 and 1.

To set the pulse width of an existing PWM signal on a particular pin, use:

    /pwmpw/[Pin Number]/[pulse width (microseconds)]

###Pulse Input
Pulse input is used to measure the duration and frequency of changing digital signals. You can learn more [here](https://github.com/ytai/ioio/wiki/Pulse-Input).

To poll a pin for the latest positive pulse duration and display the result in your browser window, use:

    /pulsepos/[Pin Number]

To poll a pin for the latest neg pulse duration and display the result in your browser window, use:

    /pulseneg/[Pin Number]

To poll a pin for the frequency of the pulse signal and display the result in your browser window, use:

    /pulsefreq/[Pin Number]