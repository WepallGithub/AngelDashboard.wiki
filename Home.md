### Angel Dashboard


This project is created as part of the **Human Safety Angel** created by [CENTIC](https://centic.es/).

The Angel Dashboard is just a Windows application that communicates with the **Angel Middleware** using MQTT protocol, and provides visual information about tracking on a palletizing cell equiped with position tracking technology [(Decawave)](https://www.decawave.com/).

A common scenario in a palletizing cell, specially with the irruption of the latest technologies, is trying to **regulate the robot arm's speed**, based on the **proximity of the workers around it**, at the point of stop when the worker is too close to be considered "safe". This application tries to reflect that in a simple and comprehensive way.

This specific application is a demo, and also a mockup for what is considered a "Teach Pendant" for a robot controller, and is conceived to run side by side with the Angel Middleware services on the same machine (localhost) for the sake of simplicity because, in addition to the tracking devices already mentioned, you would need also a real palletizing cell with a real robot. 

That's why we decided to emulate a real cell using a virtual one, alogside a fake worker that moves around the robot to trigger several proximity alerts, that get reflected inside the dashboard in the way of color codes, shading from green to red, gradually, as the alert level increases.

This also demonstrates the communication workflow using the MQTT broker depoyed by the Angel Middleware. Our application sends the tracking signals to the Angel Middleware, and reads from it to emulate the workflow in real life, making the robot controller slow down when the Middleware sends alert messages, and also reflecting the data inside a minimal logging chart.