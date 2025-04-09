# Final Project - System Command Executor via MQTT

## Project Overview & Motivation

This project aims to implement a complete system for **remote execution of Linux system commands** using the **MQTT protocol**, allowing remote control and monitoring of a device via publish/subscribe messaging. It uses a **custom Linux char driver** to store and manage system command history within kernel space.

### Key Goals:
- Receive and execute system commands remotely over MQTT.
- Use a custom Linux char device (`/dev/syscmd`) to store commands and support seek/ioctl.
- Support historical access to past commands via `llseek` and `ioctl`.
- Integrate a Python MQTT client as part of the embedded Linux image.
- Automatically start MQTT client on boot using systemd.

---

## 📊 System Architecture Diagram

The following diagram illustrates the key components of the system and how they interact:

![System Diagram](https://github.com/cu-ecen-aeld/final-project-Pooria4484/blob/main/output.png?raw=true)

---

## Build System

**Yocto** is used as the embedded build system for this project.  
The final image will include the kernel module, Python MQTT application, and systemd integration.  
The build includes `systemd` as the init system for managing services like the MQTT client.

To support Python modules like `paho-mqtt`, the project includes the `meta-openembedded` layer (specifically `meta-python`).

---

## Hardware Platform

The hardware platform selected for this project is **Raspberry Pi 3**.

It is fully supported by the Yocto build system using the `meta-raspberrypi` layer.  
Board Support Package and instructions:  
🔗 [meta-raspberrypi GitHub Repository](https://github.com/agherzan/meta-raspberrypi)

---

## Open Source Dependencies

- [paho-mqtt](https://github.com/eclipse/paho.mqtt.python) – MQTT client in Python
- [mosquitto](https://mosquitto.org/) – MQTT broker for testing
- [busybox](https://busybox.net/) – lightweight shell tools for embedded systems
- [meta-openembedded](https://layers.openembedded.org/layerindex/branch/master/layer/meta-openembedded/) – Yocto layer for extended Python and application support

- A new Yocto layer `meta-mqtt-cmd` has been added to integrate the Python MQTT client into the target image.
- The client is written in Python and will handle incoming system commands via MQTT topics.
- Repo: [https://github.com/Pooria4484/mqtt-cmd-client](https://github.com/Pooria4484/mqtt-cmd-client)

---

## Previous Assignment Integration

| Assignment | Components Reused |
|------------|-------------------|
| Assignment 7 | Circular buffer & basic char driver |
| Assignment 8 | `llseek`, `ioctl`, mutex, and locking |
| Assignment 6 | Yocto configuration & build flow |
| Assignment 5 | systemd service setup pattern |

---

## Course Concepts Covered

- Linux char driver creation
- User-kernel space data exchange
- Synchronization via `mutex`
- IOCTL command handling
- Seek file position using `llseek`
- Multithreaded server concepts
- Yocto-based embedded system builds

---

## Extended Concepts (New Content)

These technologies are outside the course scope but included for real-world value:

- **MQTT Protocol** for lightweight publish/subscribe messaging
- **Python 3** integration in embedded Linux
- **Remote command handling and execution**
- **Systemd Integration** for service management and auto-starting the MQTT Python client.
- **meta-openembedded usage** for additional package availability

---

## Shared Material

This is an individual project and does not include any reused material from other courses or previous semesters.

---

## Code Structure Plan

All development will be hosted in this repository:

- `/driver/` – Linux char device source code
- `/mqtt-app/` – Python MQTT client script
- `/images/` – Diagrams and architecture drawings
- `/meta-.../` – Yocto layer for integration
- `/docs/` – Markdown documentation and test results

---

## Team Member

| Name   | Role                                |
|--------|-------------------------------------|
| Pouria | Full system implementation & design |

---

## Project Schedule

The project is divided into 3 sprints. For details, see the  
👉 [Schedule Wiki Page](https://github.com/cu-ecen-aeld/final-project-Pooria4484/wiki/Schedule)

---

## GitHub Project Board

All deliverables and sprint tasks are tracked here:  
🔗 [aesd-course-project-board-final](https://github.com/Pooria4484/aesd-course-project-board-final)
