##Welcome to ioio-rest!
###What is it?
The purpose of this project is to provide a simple HTTP-based interface for working with the popular [IOIO](https://github.com/ytai/ioio) external hardware accessory for Android.  
###Why is it useful?
The IOIO is well supported and carefully documented, but still has a steep learning curve due to its requiring that all project code be written in the form of an Android app.  This means that newer users have to get involved with UI design, multithreaded programming in Java, and a number of other tricky issues just to use the IOIO board for even simple commands.

###How does this project help?
This project takes the form of an Android app that, when run, sets up a lightweight HTTP server on the target Android device.  The user can then use a machine on the same network to send HTTP requests to the Android device that will implement the core I/O functionality of the IOIO.  This allows a user to write their IOIO application in Python or Javascript or whatever beginner friendly language they choose, as long as they're willing to sacrifice the latency and bandwidth provided by directly coding an Android application.

###Getting Started
Initial setup instructions for IOIO-Rest are [here](https://github.com/bplevin36/ioio-rest/wiki/IOIO-Rest-Setup/).

Prototypes for the HTTP requests used to operate IOIO-Rest are [here](https://github.com/bplevin36/ioio-rest/wiki/IOIO-Rest-Basic-Use/).