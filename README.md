![Illustration of a drone following waypoints over a campus and marking litter](assets/banner.svg)

# A Drone-Based Smart Waste Monitoring System Incorporating YOLOv5 and Cloud Workflow Automation

A drone photographs a large area, a custom YOLOv5 model finds the trash in the images, and the responsible authorities are alerted through ServiceNow.

**Contents:** [Problem](#problem-statement) · [Solution](#solution) · [Architecture](#system-architecture) · [Components](#components) · [Repositories](#repositories)

## Problem Statement

Authorities responsible for the sanitation of large areas or institutions need a way to evaluate the work of their subordinates. Today that means inspecting each site in person, even when sites are kilometers apart. This project gives them a method that requires no manual inspection.

## Solution

- **Detect:** aerial images taken by a drone are run through a custom YOLOv5 model trained on images of trash.
- **Alert:** if the number of detections exceeds a set threshold, an alert is sent to the authorities as a ServiceNow incident.
- **Store:** the inferred images are kept in Amazon S3, with a reference to each one in the database.
- **Review:** the images from any given flight can be viewed in the web client.

![Mission lifecycle in six steps: plan, launch, fly and capture, detect, report, review](assets/mission-lifecycle.svg)

## System Architecture

![Architecture diagram: the server on EC2 connects the drone companion app, ground station, web app and trash detection client; the client also uses Amazon S3 and ServiceNow; the ground station controls the drone over MAVLink](assets/architecture.svg)

| Link | Protocol | Purpose |
| --- | --- | --- |
| Companion app ↔ server | WebSocket | Drone command and location tracking |
| Companion app and server | REST API | Fetch missions |
| Server ↔ ground station | WebSocket | Listen for commands, transmit location |
| Ground station → server | REST API | Post flight details |
| Ground station → drone | MAVLink | Flight control |
| Trash detection client ↔ S3 | HTTP | Upload images, receive their URLs |
| Trash detection client → server | REST API | Update flight details |
| Trash detection client → ServiceNow | REST API | Create tickets |
| Web app → server | HTTP | Fetch image URLs for a given `flight_id` |

## Components

### Drone Command App

The operator's mobile app, used to plan and run flights.

1. **Add new missions:** uses the **Google Maps API** to let the user create missions for the drone, which are stored in MongoDB.
2. **Command the drone:** uses the **WebSocket API** to tell the ground station to fly the mission chosen by the user.
3. **Live tracking:** shows the drone on a map as it completes its mission, using the same WebSocket connection.

**Tech stack:** Flutter, WebSockets API, REST API<br>
**Repository:** [drone-control](https://github.com/shashi007-hub/drone-control)

![Five screens of the companion app: home, drone command, mission form, mission map and live tracking](https://user-images.githubusercontent.com/37980605/214494531-186082d2-e97d-4e36-ad01-c53c21c85e77.png)

### Ground Station and Drone (DroneKit)

DroneKit is a Python API for communicating with ground stations and UAVs. It wraps the ArduPilot API for flight control and uses the **MAVLink** protocol.

**On the drone**

- The flight controller, a PixHawk, can communicate with the onboard computer as well as the companion computer on the drone.
- The onboard computer enables the drone to take pictures programmatically when a waypoint is reached.
- The camera is a GoPro Hero 9 Black.

**On the ground station**

- It connects to the main server over a WebSocket, listens for the `LAUNCH` command, and broadcasts the drone's location and arming status.
- Once a mission is completed, it creates a flight on the server for the given mission ID.
- The returned **`flight_id`** is then used by the Trash Detection Client.

The ArduPilot simulator is used for local development.

**Tech stack:** ArduPilot SITL, DroneKit SDK, WebSockets using asyncio<br>
**Repository:** [dronekit_websockets](https://github.com/shashi007-hub/dronekit_websockets)

![ArduPilot simulator running a mission, with the MAVProxy console and map](https://user-images.githubusercontent.com/37980605/214494436-36776372-c267-40e9-9769-833dc1604ad1.png)

### Trash Detection Client

A GPU-enabled client that detects trash in the images captured by the drone.

![Detection pipeline: images and flight id, YOLOv5 inference, upload to S3, flight update, then a ServiceNow incident if detections exceed the threshold](assets/detection-pipeline.svg)

1. The script accepts a flight ID and runs inference on a folder of images.
2. It uploads the images to Amazon S3 and keeps a reference URL to each one.
3. It updates the flight details in the database based on the number of detections.
4. After inference, it creates an incident in ServiceNow.

The custom-trained YOLOv5 model has an accuracy of **56%**.

**Tech stack:** YOLOv5, REST API<br>
**Dataset:** [MarineLitter 4K (Roboflow Universe)](https://universe.roboflow.com/alexandros-petkos/marinelitter-4k-test)<br>
**Repository:** [projectschool](https://github.com/shashi007-hub/projectschool)

*Inference on three drone images:*

![Terminal output of the detection script processing three images with 15, 4 and 6 detections](https://user-images.githubusercontent.com/37980605/214497693-bda77114-072e-48ad-bcc1-071cf232c6a6.png)

*The resulting ServiceNow incidents:*

![ServiceNow incident list showing one incident per image with its detection count](https://user-images.githubusercontent.com/37980605/214499109-d80fb8c6-fa17-48bb-a404-2c16d8e2c543.png)

### Backend

An Express.js server with a MongoDB instance hosted on Atlas. It runs on the Amazon EC2 free tier, with Amazon S3 as the image store.

It acts as both a CRUD server and a WebSocket server. It serves three resources (**missions**, **flights** and **images**) and handles location tracking and drone command.

**Tech stack:** Express.js, MongoDB Atlas, WebSockets, Amazon EC2, Amazon S3<br>
**Repository:** [Mission-Store](https://github.com/shashi007-hub/Mission-Store)

### Web Application

A React application for viewing the inferred images. Entering a flight ID fetches and displays every image from that flight.

**Author:** Prudhvi Reddy<br>
**Repository:** [Swach-Campus-Ngit](https://github.com/Prudhvi472/Swach-Campus-Ngit)

| Enter a flight ID | View its images |
| --- | --- |
| ![Web app form asking for a flight number](https://user-images.githubusercontent.com/37980605/214505663-65b1518e-de41-428a-95d2-c313fbebcac2.png) | ![Web app gallery of aerial images from one flight](https://user-images.githubusercontent.com/37980605/214505814-a17b0bf1-5d0d-4c44-afc7-39705075c74f.png) |

## Repositories

| Component | Repository | Built with |
| --- | --- | --- |
| Drone Command App | [drone-control](https://github.com/shashi007-hub/drone-control) | Flutter |
| Ground station | [dronekit_websockets](https://github.com/shashi007-hub/dronekit_websockets) | Python, DroneKit |
| Trash Detection Client | [projectschool](https://github.com/shashi007-hub/projectschool) | YOLOv5 |
| Backend | [Mission-Store](https://github.com/shashi007-hub/Mission-Store) | Express.js, MongoDB |
| Web application | [Swach-Campus-Ngit](https://github.com/Prudhvi472/Swach-Campus-Ngit) | React |
