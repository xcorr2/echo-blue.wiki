# Software-defined radio FM receiver and transmission system
## Topic
Topic D: RTL-SDR embedded device network.

## Project Overview
This project demonstrates the capabilities of a remotely accessible radio system. In particular, the project will be focused on an AM/FM radio system, however this could be expanded to any region on the frequency spectrum. The RTL-SDR dongle will be used to capture and demodulate these audio broadcasts and will transmit this data to other devices connected to the network. In effect, it will act as an audio server that will tune to the desired frequency and handle the demodulation and audio processing before sending this on to connected clients. The two types of clients will include PCs connected to the remotely hosted TagoIO dashboard as well as ESP32 M5 Core2 devices. On the dashboard, users will be able to schedule recordings in advance on their desired frequency, and once the RTC timer reaches this time, it will capture the information and upload the recordings to the dashboard. Furthermore, if the frequency supplied by the client is a valid FM radio station, the RTL-SDR will attempt to decode the digital RDS (radio data system) information and display this information to the receiving clients. Further functionality will be enabled on the Core2, such as a GUI and gesture control to control the speaker's volume. 

## System Level Overview

### DKIW / System Architecture Pyramid
![Pyramid](https://github.com/user-attachments/assets/4e86d110-847f-4057-86ab-4e570d1aec7f)

### Radio Node Process Diagram
The 'radio' node is comprised of an RTL-SDR dongle connected to a PC or Raspberry Pi. This node serves to receive the desired radio frequency samples, demodulate, and transmit this data to the receiver/client nodes. The process diagram for this node is below:

![Node_radio](https://github.com/user-attachments/assets/22d31d0f-aa07-4b39-82f5-679039818876)

### Receiver Node Process Diagram
The 'receiver' node is any client connected to the radio node either via Bluetooth directly (when in range). Or remotely via the internet using HTTP requests. The node itself can be either a PC or an ESP32 CORE2 M5, which will access the recordings from the radio node and can play the audio via streaming directly or via the TagoIO dashboard. Below is the process chart of this receiver client node:

![Node_receiver](https://github.com/user-attachments/assets/241fd1f2-a4b1-4c7b-8ba4-c8b80050a139)

### Wireless Communication Protocol Diagram
Multiple wireless communication protocols are used in this radio system. The first of which is the actually incoming wireless radio data. Whilst the receiver node can capture any arbitrary radio spectrum information, if the user tunes the device to a valid radio station, the system will attempt to demodulate the data into audio and extract the RDS information sent by the station. The recorded data will then be processed by the radio node before being sent either to the dashboard via HTTP or to a connected client/receiver node directly via Bluetooth. The below diagram also demonstrates the use-case when the SDR radio node is located far from the receiver, so that via the internet and HTTP requests, it can still access this data no matter where it is in the world.

![Project_comms_diagram drawio (2)](https://github.com/user-attachments/assets/4f5192b5-9350-45ab-be93-2fe90fd14a61)

## Integration and Implementation
#### Receiver Node Sensor
- Accelerometer: Gesture-based control of volume from direction of movement.

#### Radio Node Sensor
- Radio Receiver: Reception of VHF wireless spectrum.

#### Web Dashboard and Viewer
- Dashboard: TagoIO remotely hosted web dashboard, communication via HTTP. Will display statics and uploads of recent radio recordings.


### Outline of group task allocations
Whilst this project will remain flexible and allow for tasks to change over time, some basic responsibilities are outlined in the below table:

| Team Member | Responsibilities |
|-------------|------------------|
| **Member A** | - SDR drivers  <br> - Data streaming capabilities, latency integration, and decoding  <br> - Post-processing requirements, audio quantisation, and packet format |
| **Member B** | - Integration of user interface and user-defined variables  <br> - User control BLE protocol  <br> - Management of user-defined variables, GUI updates, accelerometer data |
| **Member C** | - SDR drivers  <br> - Frequency demodulation, FFT, and frequency correction algorithms  <br> - HTTP integration and control protocol |

## Gantt chart
![image](https://github.com/user-attachments/assets/3f13acf6-17ce-42f6-8da4-b60c246ee7ad)

## Deliverables
| Number | Deliverable | Performance Indicator | Key Metric |
|-------|-----|---------|---------|
| 1 | FM Radio Receiving | The project will seek to deliver processing, reception and controlled scanning of the VHF EMF frequency. Including target center frequencies for FM radio reception. Enhanced progress will allow for reception of alternative modulation sources such as AM in the same radio spectrum. | Successful audio acquisition rate across the 88-108 MHz FM band with signal strength ≥ -60 dBm |
| 2 | Data Streaming | The project will seek to enable full duplex Bluetooth data streaming to carry audio packets from the radio node to the receiver node. | Streaming latency < 200ms |
| 3 | Radio Control | The receiver node should be able to control center frequency, bandwidth and gain of the SDR to effectively change stations. | Command response time < 500ms |
| 4 | Gestures and Higher Functionality | The receiver node should possess improved functionality to control volume using gestures. A GUI should be implemented to allow improved control of user defined variables. Station presets will be implemented to allow for easier use. | Gesture recognition accuracy near-perfect. |
| 5 | Alternative Connection Sources | HTTP will be used to emulate the functionality of the receiver node over the internet. Effectively allowing the radio node to be placed anywhere with Wi-Fi reception. | High fidelity connection, minimized data loss and connection downtime. |

