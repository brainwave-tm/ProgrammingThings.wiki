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
- If *no* faces are detected, the image is saved as 'feed.jpg' and *replaces* the existing image there. This provides a way to have a 'running feed' which can be viewed at a regular interval on the frontend UI. It is run through a function called `editSavedImage()` which adds a small label reading 'Scanning...' on the top-left of the image (if the system is armed) using another more advanced image manipulation library called [Jimp](https://www.npmjs.com/package/jimp)