The PI Middleman consists of a python file that enables the image recognition to communicate with the API.

The file consists of functions called from the main loop of the program.

## How the MQTT is integrated
The MQTT is integrated using the PAHO MQTT library.
A client was created using the library and is then connected to the broker using the .connect() command.
Once connected the client is subscribed to the 'ARM_SYSTEM' topic.
The .publish() command was used for the topic.
As the pie turns off the last commands are to publish that it is now offline to the 'PI_ONLINE' topic and disconnect the client.

## Image Capture
Image capture was done doing pygame python library.
In order to limit the amount of data sent to the API the image size is limited to 640x480 which still shows a clear enough image for the facial recognition and for people to be recognisable.
