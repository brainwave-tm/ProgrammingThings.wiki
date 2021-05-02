My API is programmed in **Node Express** and uses **Node-RED** to host an MQTT broker called **[Aedes](https://flows.nodered.org/node/node-red-contrib-aedes)**.

In order to allow the various components of the system to interact remotely (not on a local network, i.e. over the internet) I implemented a REST API using Node Express. With this I implemented three sets of RESTful routes:
- Events (/api/events)
    - `GET /` - A paginated endpoint returning all the latest events that have been sent to the system (the Pi turning on and off, the system being armed and disarmed, and faces being detected.
    - `GET /status` - Returns the current status of the Pi (online/offline) and the current armed status (armed/disarmed).
- Feed
    - `GET /recent-faces` - A paginated endpoint returning links to images of all recently detected faces.
- Upload
    - `POST /upload` - Accepts a file, and a request body containing the result of the facial recognition functionality. It will then use the information to save the file either to the generic 'feed' image (if no face detected), or to a separate 'detected faces' directory if a face is detected.

## The Upload Functionality (in depth)
When a request is sent to the upload endpoint, it is first validated to ensure it has the right fields, using lines such as these:

```javascript
if(req.body.detected === undefined) return res.send(gen({code: api_responses.INVALID_BODY, message: "Couldn't find 'detected' in your body"}));
```

Once the request passes these checks, the image that was sent as part of the request is read into a library called **[sharp](https://www.npmjs.com/package/sharp)** which is a basic image manipulation library. It has the functionality to resize images to web-friendly size, for example 640x480:

```javascript
// Resize the image to a web-friendly size //
const sharp_image = sharp(file.data);
sharp_image.resize({height: 480, width: 640})
```

After this, depending on the value of the 'detected face' parameter sent with the request, the code does one of two things:
- If *no* faces are detected, the image is saved as 'feed.jpg' and *replaces* the existing image there. This provides a way to have a 'running feed' which can be viewed at a regular interval on the frontend UI. It is run through a function called `editSavedImage()` which adds a small label reading 'Scanning...' on the top-left of the image (if the system is armed) using another more advanced image manipulation library called [Jimp](https://www.npmjs.com/package/jimp) which can 'blit' (apply) images to other images.
- If a face *is* detected, the image is saved using the current Date/Time value (to make it unique) in a separate folder, and using the coordinates and name sent through with the request, blits a rectangle image onto the image to draw around the detected face as well as a label reading the detected name:
![Image with rectangle](https://camo.githubusercontent.com/9bfa6ab98461c2b427ea56fdfe5a79b2cc66485b5fbef6104b436ee9a6cec944/68747470733a2f2f692e696d6775722e636f6d2f3454716c6455432e706e67)

For example, to blit the 'recognised' (green) rectangle around the recognised user's face, Jimp first reads in the image and then applies it using some calculations. It also works out the 'central' position to place the text at, so it appears center-aligned on the final image.
```javascript
Jimp.read("./assets/rect_recognised.png", (rect_err, rect) => {
    if(rect_err) throw rect_err;
    
    // Work out the top-right and bottom-left positions of the rectangle, which is all we need to resize and position the rectangle //
    let top = eval(coords[0]);
    let right = eval(coords[1]);
    let bottom = eval(coords[2]);
    let left = eval(coords[3]);
    
    // Work out the width and height //
    let width = right - left;
    let height = bottom - top;
    
    // Work out how wide (in pixels) the text will be //
    var textWidth = Jimp.measureText(font, name);
    
    // Resize and blit the rectangle and label //
    rect.resize(width, height);
    img.blit(rect, left, top).print(font, (left + (width / 2)) - textWidth / 2, top - 40, name).write(path);
})
```

## MQTT and Node-RED
I set up a Node-RED instance running on my server: [Homesecurity Node-RED Flow](https://homesecurity.jakestringer.dev/).

This has a plugin called [Aedes](https://flows.nodered.org/node/node-red-contrib-aedes) running on it, which enables MQTT functionality and allows us to send and receive commands through it.

We created an MQTT singleton to use on my Express server, which enabled MQTT functionality to 'listen' to requests being sent through certain topics, and then called certain functions or subscribed to other topics:

```javascript
var mqtt = require('mqtt')

class MQTTClient {
    constructor() {
        var options = {
            clientId: (process.env.LOCAL === "true" ? "LOCAL_INSTANCE_" : "SERVER_INSTANCE_") + 'file_api',
            username: process.env.BROKER_USERNAME,
            password: process.env.BROKER_PASSWORD,
            clean: true
        }

        this.client = mqtt.connect('mqtt://homesecurity.jakestringer.dev', options)

        this.client.removeAllListeners();
    }
}

module.exports = new MQTTClient();
```

And the message listener:
```javascript
client.on('message', function (topic, message, packet) {
    console.log("Received information from client: ", topic, message.toString())
    if (topic == enums.EVENT_TYPE.PI_ONLINE || topic == enums.EVENT_TYPE.ARM_SYSTEM) {
        let event = new eventModel({type: topic, timestamp: Date.now(), value: message});
        event.validate((err) => {
            if (err) console.log("Error in message: " + err.message)
            event.save()
                .then(doc => console.log("Event Saved in DB: " + doc.toString()))
                .catch(err => console.log("Error in saving: " + err.message))
                .finally(() => console.log("Done"));
        })
    }
});
```