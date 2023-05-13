### Angel Dashboard


This project is created as part of the **Human Safety Angel** created by [CENTIC](https://centic.es/).

The Angel Dashboard is just a Windows application that communicates with the **Angel Middleware** using MQTT protocol, and provides visual information about tracking on a palletizing cell equiped with position tracking technology [(Decawave)](https://www.decawave.com/).

A common scenario in a palletizing cell, specially with the irruption of the latest technologies, is trying to **regulate the robot arm's speed**, based on the **proximity of the workers around it**, at the point of stop when the worker is too close to be considered "safe". This application tries to reflect that in a simple and comprehensive way.

This specific application is a demo, and also a mockup for what is considered a "Teach Pendant" for a robot controller, and is conceived to run side by side with the Angel Middleware services on the same machine (localhost) for the sake of simplicity because, in addition to the tracking devices already mentioned, you would need also a real palletizing cell with a real robot. 

That's why we decided to **emulate a real cell using a virtual one**, alongside a fake worker that moves around the robot to trigger **several proximity alerts**, that get reflected inside the dashboard in the way of **color codes**, shading from green to red, gradually, as the alert level increases.

This also demonstrates the communication workflow using the **MQTT broker** depoyed by the Angel Middleware. Our application sends the **tracking signals to the Angel Middleware**, and reads from it to emulate the workflow in real life, making the robot controller slow down when the Middleware sends alert messages, and also reflecting the data inside a minimal logging chart.

### DEPLOYMENT

_NOTE: If you want, you can see a video with all these steps [here](https://www.youtube.com/watch?v=3dH0M-XKaTE)._

1. Run [Docker Desktop](https://www.docker.com/products/docker-desktop/) or download and install it on your Windows PC.
2. Get the Angel Middleware. To do this, open a Powershell instance and write the following:
`docker - v`
`docker pull centicmurcia/angel`
3. When the download process is done, write the following:
`docker run -d centicmurcia/angel`
4. Now the Middleware services should be running, you can check it in Docker Desktop.
5. Download the Angel Dashboard from [here](https://ecosystem.wepall.com/WepallBuilds/DockerExecutable).
6. Extract it in your drive, and after the self-extraction process, execute the AngelDashboard.exe that's inside the created folder.

### HOW TO USE

The application is mostly a **mockup for a real Teach Pendant**, so most of what you see is just an aesthetic representation with no practical use.
But the important thing here, is the **communication with the Angel Middleware**, and how the tracking data is transmited and reflected back to the app via MQTT. If you got it right, it should display a moving beacon with different color shades (from green to red) around the robot arm. If you see a gray beacon, then you are missing communication with the middleware. Repeat the process and try again.
You can see also a chart containing a **data log** for the last 30 seconds, based on alert levels.

