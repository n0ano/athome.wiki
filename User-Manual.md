# AtHome User Manual
The AtHome app is a whole house solution designed to monitor and control the intelligent features of your home.  It can:
* Monitor the energy usage of your house as reported by an eGauge device.
* Show weather/forecast information from a Weather Underground personal weather station, NOAA city, OpenWeather city.
* Display current temperature from ecoBee thermostats and set temperature hold states
* Display streaming video from IP cameras
* Monitory and control intelligent X10, Tp-Link, and Wemo electrical outlets
* Act as a digital photo frame
## Display
The display is divided into 3 sections:
1. The top area shows energy usage from an eGauge monitoring system.  The display shows 3 icons (the electric grid, the house or analog clock, and a solar array).  Note that this area can be disabled in the **eGauge configuration** section if you don't want it.  There are also 2 arrows on the display to show how electricity is flowing:
* A red arrow from the grid to the house indicates that the house is consuming (e.g. buying) power from the grid whereas a green arrow from the house to the grid indicates that the house is generating  (e.g. selling) power to the grid.
* A white arrow between the house and the solar array shows whether the solar array is generating power or not.
2. The middle area shows the current weather both outside of the house (obtained from a Weather Underground personal weather stations, NOAA city data, or OpenWeather city data) and inside the house (obtained from ecoBee thermostats).  Also, the outside weather shows barometric pressure (the icon shows up arrows for a rising barometer, down arrows for a falling barometer and no arrows for a steady barometer), wind direction and speed, and rain fall.  Note that this area can also be disabled in the **Weather configuration** section.
1. The bottom area monitors and controls intelligent electrical outlets.  Currently X10 (with some huge caveats detailed in the __Device support__ section) and Tp-Link outlets are supported.

More details on the display are provided in the **Operation** section below.
#### Phone vs Tablet
The app will work properly on either a phone or a tablet but there are some configuration settings that you should use when running on a phone (the app likes having the wide display offered by a tablet).  Both the _eGauge_ and _Weather_ configuration dialogs offer a set of **Layout** radio buttons.  Selecting **Phone** will create a display with vertical elements more suitable for a phone.  Selecting **Tablet** will create more horizontal elements that display nicely on a tablet.  Note that the **Tablet** display will still work on a phone but the display will be truncated if you hold the phone in portrait mode although it should display properly if you hold the phone in landscape mode (a lot of scrolling will be required in this mode).
# Configuration
Given that the app is accessing slightly sensitive information there is a certain amount of configuration that is required to enable the different devices.
### eGauge
There are only three things to configure for an eGauge controler - layout, progress bar, and server url.
* **Layout** offers 3 choices:
1. None - The eGauge area will not be shown
1. Tablet - The eGauge area will use larger icons that are easier to see on a tablet.
1. Phone - The eGauge area will use smaller icons that fit on a phone in portrait mode.
* **Progress bar** This is a vertical bar that shows when the eGauge data will next be updated.  When the bar reaches the top the eGauge data is updated and the bar drops down to the bottom.
* **Server** presents an edit field where the URL for the eGauge device is entered.  The server URL must begin with a protocol (e.g. _http://_).  The server name itself can be the local machine name (if you only want to access the device from your local Wifi network) or the cloud based name (typically using a suffix of _.d.egauge.net_).  For example, my eGauge device can be specified as either _http://n0ano-eg_ or _http://n0ano-eg.d.egauge.net_.  Note that this app does _not_ deal with eGauge security, if your device has enabled site-wide security you will not be able to talk to it.
### Weather ###
The Weather configuration dialog presents 3 different controls - Layout, progress bar, and Weather Underground server.
* **Layout** the same 3 choices that the eGauge section provides:
1. None - The weather area will not be shown
1. Tablet - The weather area will utilize the space on a tablet by presenting a single row consisting of temperature, barometric pressure, wind info, and rain fall.
1. Phone - The weather area will fit on a portrait oriented phone by showing two rows - temperature on row 1 and barometric pressure, wind info and rain fall on the 2nd row.
* **Progress bar** Similar to the eGauge configuration there is a vertical bar that shows when the weather data will next be updated.  When the bar reaches the top the weather data is updated and the bar drops down to the bottom.
* **Station ID** - this is an editable text field that contains the Weather Underground station ID that you wish to use.
### Thermostat ###
There are 2 controls currently available for thermostats - Layout and ecoBee configuration (ecoBee is the only intelligent thermostat supported at this time).
* **Layout** the two choices are:
1. None - The thermostat area will not be shown
1. Show - Thermostat data will be shown as a two column wide table with an icon, current temperature and device name for each of the ecoBee thermostats in the house.
* **ECOBEE CONFIGURATION** - pressing this button will bring up a new dialog to configure the ecoBee thermostats.  The dialog will show the current **App Key**, **Access Token**, **Refresh Token** values, and buttons to authorize ecoBee access (ecoBee authorization is complex enough to require a separate section in this document titled **ecoBee Configuration**).
### Outlets ###
Three areas that need to be configured for outlets:
* **Battery** - the app was designed to work as an always on tablet placed in a convenient location in the house, providing instant access and control.  The problem is the battery in an Android tablet (or phone or any mobile device) is not designed to be connected to a charger 24/7.  (Trust me, I know.  I inadvertently did this to 2 phones and destroyed them.  The battery will eventually, in my case it took about a year, outgas and build up enough pressure to break the back off your device.)  To alleviate this problem the AtHome app uses a controlled outlet to turn power on and off to the device so that the device is not being charged constantly.  The **Battery outlet** selector chooses which intelligent outlet controls the power to the Android device.  When the battery charge on the Android device drops below **Battery min%** the outlet is turned on.  When the battery charge gets above **Battery max%** the outlet is turned off.
* **X10 CONFIGURATION** - this button brings up a new dialog to configure X10 controls but,as discussed under **Device support**, the app sort of controls X10 devices but only if you have installed my own X10 remote control software.  Doable but not for the faint of heart and only available if you run your own Linux based HTTP server.
* **TP-LINK CONFIGURATION** - this button brings up a new dialog to configure Tp-Link intelligent switches.  The configuration is very simple, there is a text edit field for your Tp-Link user name and another for your Tp-Link password.  Note that initial configuration and setup of Tp-Link outlets is outside the scope of the AtHome app, use the Tp-Link **Kasa** app for that chore.
### Developer
This dialog presents 2 options that are only of interest to a developer on this app:
* **Debugging prints** - if checked then extra debugging prints (basically all ethernet requests) are sent to the Android console.
* **Battery level %** - if 0 then the battery level is obtained from the Android device itself.  Any other number will cause the app to not check the device and just set the battery level to this number (useful when debugging the battery control for an intelligent outlet, not much use otherwise).
### About
Shows the version number of the app, acknowledges the authors of some of the icons used by the app, and (most importantly) the **USER MANUAL** button will spawn a browser that goes to this wiki page.  (The circular progress indicator doesn't mean anything, it's just there for the fun of it.)
#### ecoBee Configuration
ecoBee uses a token based authentication scheme that, unfortunately, requires a rather baroque set of handshakes in order to get the app in sync with the ecoBee servers.  AtHome tries to make the process as easy on the user as possible but there are still a set of steps that require operator intervention.  Pressing the **ecoBee Configuration** button in the **Thermostat** dialog starts this process.
* A new dialog will popup up showing an **Api Key**, **Access Token**, **Refresh Token**, **HOW TO AUTHORIZE** button and **CREATE PIN** button.  The **Api Key** is crucial to this process and will be filled in by the user (don't worry, it's 32 random characters but you don't have to type it in manually) while the **Access Token** and **Refresh Token** fields are informative only.
* Pressing the **HOW TO AUTHORIZE** button brings up a new dialog that contains instructions on how to proceed and a **Start** button.  Read the instructions for the details and then hit the **Start** button.
* This will spawn a browser that goes to the ecoBee login portal.  Login to the web portal, create a new app, which generates a new Api Key and then copy that key to the clipboard.
* Switch back to the AtHome app and paste that key into the **Api Key** field.
* Press the **CREATE PIN** button which will bring up a new dialog that contains a new 4 character PIN (the dialog also shows your **Api Key** but this is only for reference.
* Switch back to the browser and use the ecoBee web portal to validate that PIN.
* Switch back to the AtHome app and press the **Validated PIN** button and everything should then work.

As advertised, rather baroque, but you really only have to copy/paste one 32 character key, remember one 4 character PIN and switch back and forth between the AtHome app and a browser a few times.
# Operation
Operation is fairly straight forward.  The app will continuously get the status of the eGauge device, the weather, and all intelligent outlets and display that status.  The app tries to minimize internet traffic by only checking eGauge status every 10 seconds, weather status ever 60 seconds (the weather doesn't change that rapidly), and the outlet status every 10 seconds.  Likewise, there's a status bar to the left of the inside and outside temperatures showing when they will be update.
### eGauge display
Note that, in addition to the arrows indicating how power is flowing, there is an explicit value for the instantaneous watts going to/from the grid, to/from the house and to/from the solar array under each icon.
### Weather display
Pressing the _house_ icon will bring up a dialog showing the minimum and maximum temperatures and when they occurred during the last 24 hours.  The _barometric_ icon will show up arrows for a rising barometer, down arrows for a falling barometer and no arrows for a steady barometer (it also shows no arrows when the app first starts, the app uses a trailing average that needs 10 minutes of data).
Although the app can monitor multiple weather stations it will only show one station at a time.  Just swiping left or right in the weather display will switch to the next/previous weather station.
#### Thermostat
This is a two column table showing the current temperature for every thermostat in the house.
##### Thermostat hold
Pressing the _house_ icon brings up a dialog that allows you to set a hold on that specific thermostat.  **Temp:** is a number picker that chooses what temperature you want to set the thermostat to.  **Hold until:** controls whether you want the hold to last until the next programmed event (**Next period**) or permanently (**Forever**).  Pressing the **HOLD** button will establish the thermostat hold.  Pressing the **RESUME** button will ignore everything else on this page and immediately resume the thermostat program.

Note that if a hold is in effect then the temperature will be shown in red.
### Outlets
There is an icon and label for every intelligent outlet the app knows about.  The icon will be normal if the outlet is on and the icon will have a slash through it if the outlet is off.  Pressing the icon will change the state of the outlet, turning if off if it was on or turning it on if it was off.

Doing a long press on the icon put the outlet in a pseudo-hold state.  It's icon will change color to red (to indicate it's in a pseudo-hold state) but short pressing the icon will still turn the outlet on and off.  The difference is the outlet will be ignored for battery purposes (this feature was useful in debugging the battery control code but probably isn't very useful otherwise but it doesn't hurt anything so I decided to leave it in.)
# Device support
* eGauge
* Weather Underground (for personal weather stations)
* NOAA weather (for USA cities)
* OpenWeather (for international cities)
* ecoBee thermostats (I'd like to support Nest but they seem to have frozen their developer program and I'm not interested in trying to reverse engineer their API).
* Tp-Link outlets
* X10 - sort of support.  The problem is that there is no official API to control X10 devices.  I have written some simple perl scripts that, in conjunction with the **Heyu** Linux package allow remote control of X10 devices.  The problem is that this solution requires that you have an HTTP server (running Linux) that has an RS-232 serial connection and an X10 CM11A controller.  (There is an X10 Wifi Hub available but there's not publicly available documentation for an API to that hub.  If an API is ever documented then the app will be updated to support it.)