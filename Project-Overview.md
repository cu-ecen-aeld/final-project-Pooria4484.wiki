# Final Project - System Command Executor via MQTT

## Project Overview & Motivation

This project aims to implement a complete system for **remote execution of Linux system commands** using **MQTT protocol**, allowing remote control and monitoring of a device through standard publish/subscribe messaging. It uses a **custom char driver** to store commands and manage history within the Linux kernel space, ensuring secure and trackable access.

### Key Goals:
- Enable execution of system commands via MQTT messages.
- Use a custom Linux char device (`/dev/syscmd`) to interface with user-space tools.
- Maintain a history of last N commands using kernel circular buffer.
- Allow seeking/re-execution using `llseek` and `ioctl`.
- Integrate Python-based MQTT client in the root filesystem (via Yocto or Buildroot).

---

## System Architecture

```plaintext
[ MQTT Broker ] <---> [ Python Client on target board ] <---> [ /dev/syscmd (char driver) ]


## Hardware Platform

The hardware platform selected for this project is **Raspberry Pi 3**.

It is fully supported by the Yocto build system using the `meta-raspberrypi` layer.  
Setup instructions and BSP can be found here:  
🔗 [https://github.com/agherzan/meta-raspberrypi](https://github.com/agherzan/meta-raspberrypi)
