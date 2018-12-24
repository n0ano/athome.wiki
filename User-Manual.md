# AtHome User Manual
The AtHome app can be used to monitor energy usage and control intelligent devices in the home.
## Display
The display is divided into 3 sections:
1. The top area shows energy usage from an eGauge monitoring system.  The display shows 3 icons (the electric grid, the house, and a solar array).  Note that this area can be disable in the **eGauge configuration** section if you don't want it.  There are also 2 arrows on the display to show how electricity is flowing:
* A red arrow from the grid to the house indicates that the house is consuming (e.g. buying) power from the grid whereas a green arrow from the house to the grid indicates that the house is generating  (e.g. selling) power to the grid.
* A white arrow from the house the solar array shows whether the solar array is generating power or not.
2. The middle area shows the current weather both inside (obtained from ecoBee thermostats) and outside of the house (obtained from Weather Underground personal weather stations).  Also, the outside weather shows barometric pressure (the icon shows up arrows for a rising barometer, down arrows for a falling barometer and no arrows for a steady barometer), wind direction and speed, and rain fall.  Note that this area can also be disable in the **Weather configuration** section.
1. The bottom area monitors and controls intelligent electrical outlets.  Currently X10 (with some huge caveats detailed in the __Device support__ section) and Tp-Link outlets are supported.
### Phone vs Tablet
The app will work properly on either a phone or a tablet but there are some configuration settings that you should use when running on a phone (the app likes having the wide display offered by a tablet).  Both the _eGauge_ and _Weather_ configuration dialogs offer a set of **Layout** radio buttons.  Selecting **Phone** will create a display with vertical elements more suitable for a phone.  Selecting **Tablet** will create more horizontal elements that display nicely on a tablet.  Note that the **Tablet** display will still work on a phone but the display will be truncated if you hold the phone in portrait mode although it should display properly if you hold the phone in landscape mode.
# Configuration
Given that the app is accessing slightly sensitive information there is a certain amount of configuration that is required to enable the different devices.
### eGauge
There are only two things to configure for an eGauge controler - layout and server url.
* **Layout** offers 3 choices:
1. None - The eGauge area will not be shown
1. Tablet - The eGauge area will use larger icons that are easier to see on a tablet.
1. Phone - The eGauge area will use smaller icons that fit on a phone in portrait mode.
* **Server** presents an edit field where the URL for the eGauge device is entered.  The server URL must begin with a protocol (e.g. _http://_).  The server name itself can be the local machine name (if you only want to access the device from your local Wifi network) or the cloud based name (typically using a suffix of _.d.egauge.net_).  For example, my eGauge device can be specified as either _http://n0ano-eg_ or _http://n0ano-eg.d.egauge.net_.  Note that this app does _not_ deal with eGauge security, if your device has enabled site-wide security you will not be able to talk to it.
### Weather ###
The Weather configuration dialog presents 3 different controls - Layout, ecoBee and Weather Underground.
* **Layout** the same 3 choices that the eGauge section provides:
1. None - The eGauge area will not be shown
1. Tablet - The eGauge area will utilize the space on a tablet by presenting a single row consisting of termperature (both inside and outside), barometric pressure, wind info, and rain fall.
1. Phone - The eGauge area will fit on a portrait oriented phone by showing 3 rows - outside temperature on row 1, inside temperature on row 2, and barometric pressure, wind info and rain fall on the 3rd row.
* **ECOBEE CONFIGURATION** - pressing this button will bring up a new dialog to configure the ecoBee thermostats.  Unfortunately, this process is complex enough that it warrants a separate section in this document, see **ecoBee Configuration** section for the details.
* **WEATHER UNDERGROUND CONFIGURATION** - pressing this button will bring up a new dialog to configure a Weather Underground personal weather station.  This new dialog is easy, it only has one text edit field (_Station ID_) that contains the Weather Underground station ID that you wish to use. 
### Outlets
Three areas that need to be configured for outlets:
* **Battery** - the app was designed to work as an always on tablet placed in a convenient location in the house, providing instant access and control.  The problem is the battery in an Android tablet (or phone or any mobile device) is not designed to be connected to a charger 24/7.  (Trust me, I know, I inadvertently did this to 2 phones and destroyed the.  The battery will eventually, in my case it took about a year, outgas and build up enough pressure to break the back off your device.)  To alleviate this problem the AtHome app uses a controlled outlet to turn power on and off to the device so that the device is not being charged constantly.  The **Battery outlet** selector chooses when intelligent outlet controls the power to the Android device.  When the battery charge on the Android device drops below **Battery min%** the outlet is turned on.  When the battery charge gets above **Battery max%** the outlet is turned off.
* **X10 CONFIGURATION** - this button brings up a new dialog to configure X10 controls but,as discussed under **Device support**, the app sort of controls X10 devices but only if you have installed my own X10 remote control software.  Doable but not for the faint of heart and only available if you run your own Linux based HTTP server.
* **TP-LINK CONFIGURATION** - this button brings up a new dialog to configure Tp-Link intelligent switches.  The configuration is very simple, there is a text edit field for your Tp-Link user name and another for your Tp-Link password.  Note that initial configuration and setup of Tp-Link outlets is outside the scope of the AtHome app, use the Tp-Link **Kasa** app for that chore.
### Developer
This dialog presents 2 options that are only of interest to a developer on this app:
* **Debugging prints** - if checked then extra debugging prints (basically all ethernet requests) are sent to the Android console.
* **Battery level %** - if 0 then the battery level is obtained from the Android device itself.  Any other number will cause the app to not check the device and just set the battery level to this number (useful when debugging the battery control for an intelligent outlet, not much use otherwise).
### About
Shows the version number of the app and also acknowledges the authors of some of the icons used by the app.
#### ecoBee Configuration
Unfortunately, ecoBee uses a token based authentication scheme that requires a rather baroque set of handshaked in order to get the app in sync with the ecoBee servers.  AtHome tries to make the process as easy on the user as possible but there are still a set of steps that require operator intervention.  Pressing the **ECOBEE CONFIGURATION** button in the **Weather** dialog starts this process.
* A new dialog will popup up showing an **Api Key**, **Access Token**, **Refresh Token**, **HOW TO AUTHORIZE** button and **CREATE PIN** button.  The **Api Key** is crucial to this process and will be filled in by the user (don't worry, it's 32 random characters but you don't have to type it in manually) when the **Access Token** and **Refresh Token** fields are informative only.
* Pressing the **HOW TO AUTHORIZE** button brings up a new dialog that contains instructions on how to proceed and a **Start** button.  Read the instructions for the details and then hit the **Start** button.
* This will spawn a browser that goes to the ecoBee login portal.  Login to the web portal, create a new app, which generates a new Api Key and then copy that key to the clipboard.
* Switch back to the AtHome app and paste that key into the **Api Key** field.
* Press the **CREATE PIN** button which will bring up a new dialog that contains a new 4 character PIN (the dialog also shows your **Api Key** but this is only for reference.
* Switch back to the browser and use the ecoBee web portal to validate that PIN.
* Switch back to the AtHome app and press the **Validated PIN** button and everything should then work.

As advertised, rather baroque, but you really only have to copy/paste one 32 character key, remember one 4 character PIN and switch back and forth between the AtHome app and a browser a few times.
# Operation
# Device support
* eGauge
* Weather Underground
* ecoBee thermostats (I'd like to support Nest but they seem to have frozen their developer program and I'm not interested in trying to reverse engineer their API).
* Tp-Link outlets
* X10 - sort of support.  The problem is that there is no official API to control X10 devices.  I have written some simple perl scripts that, in conjunction with the **Heyu** Linux package allow remote control of X10 devices.  The problem is that this solution requires that you have an HTTP server that has an RS-232 serial connection and an X10 CM11A controller.  (Although, I just checked and there seems to be an X10 Wifi Hub available, I'll see if I can get one and add support for it.)