##Basic Use
Before following the instructions here make sure you [set up your IOIO correctly](https://github.com/bplevin36/ioio-rest/wiki/IOIO_Setup).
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
To set a pin to a digital HIGH or LOW value, use the following command:

    /digitalout/[Pin Number]/[1 for HIGH, 0 for LOW]

To poll a pin for its digital input value and display the result in your browser window, use:

    /digitalin/[Pin Number]

###Analog In
To poll a pin for its analog input value and display the result in your browser window, use:

    /analogin/[Pin Number]