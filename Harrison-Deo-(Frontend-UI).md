The frontend UI consists of 1 small React website that allows a user to interact and view events within the home security system.

The web UI is located in the 'pt-ui' folder and can be run using the 'npm install' command followed by the 'npm start' command.

To connect to the API the URL's located in the '.env' file may need to be changed if you want to point it to a local instance of the file_api or the live version.

The UI does all of the following:
* Shows the latest image sent from the Raspberry Pi (the live camera feed)
* Show the most recent events from the system including
  * When the system is armed
  * When the system is disarmed
  * When the raspberry pi boots up and is ready
  * When the raspberry pi goes offline
  * When a face is detected (both a recognised face and an unauthorised face)
* Shows the status of the system (shows when the PI is online and whether the system is armed or not)
* Allows the user to arm and disarm the system
* Shows the 10 most recent detected faces in a grid

## Screenshot of the UI
![](https://i.imgur.com/MSdRg79.png)