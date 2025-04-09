```markdown
# 🗓️ Project Schedule - System Command Executor via MQTT

This project is organized into 3 sprints, following a logical progression from driver development to MQTT integration and final testing/documentation.

---

## 📅 Sprint Overview

| Sprint   | Focus Area                                      | Status        |
|----------|--------------------------------------------------|---------------|
| Sprint 1 | Yocto setup and base image build for RPi3        | ✅ Completed   |
| Sprint 2 | MQTT Python app & integration with char driver   | ✅ Completed   |
| Sprint 3 | Testing, optimization, final documentation       | 🔄 In Progress |

---

## ✅ Sprint 1 – Yocto Environment Setup

### Goals:
- Setup `build-rpi` using custom config
- Add all custom layers (`meta-aesd`, `meta-mqtt-cmd`)
- Confirm visibility of recipes using `bitbake-layers`
- Build `core-image-base` for Raspberry Pi 3

---

### 🔗 Related Issues

| Issue | Description | Link |
|-------|-------------|------|
| #6 | Setup Yocto build environment and build base image | [#6](https://github.com/cu-ecen-aeld/final-project-Pooria4484/issues/6) |

---

## ✅ Sprint 2 – MQTT Python App

### Goals:
- Implement basic MQTT client in Python
- Handle system command messages (e.g., `CMD:ls /etc`)
- Integrate with `/dev/syscmd` driver
- Build and include Python MQTT app in final Yocto image
- Autostart MQTT client on boot using systemd

### 🔗 Related Issues

| Issue | Description | Link |
|-------|-------------|------|
| #7 | Implement initial MQTT client and test broker connection | [#7](https://github.com/cu-ecen-aeld/final-project-Pooria4484/issues/7) |
| #8 | Integrate Python client into Yocto image and test systemd autostart | [#8](https://github.com/cu-ecen-aeld/final-project-Pooria4484/issues/8) |

---

## 🔄 Sprint 3 – Final Testing & Documentation

### Goals:
- Functional and stress test of MQTT-to-driver flow
- Edge-case validation for circular buffer and IOCTL
- Polish documentation and diagrams
- Finalize demo and README with usage instructions

### 🔗 Related Issues

| Issue | Description | Link |
|-------|-------------|------|
| #9 | Final test & validation of end-to-end MQTT char driver | [#9](https://github.com/cu-ecen-aeld/final-project-Pooria4484/issues/9) |
| #10 | Complete final documentation and diagrams | [#10](https://github.com/cu-ecen-aeld/final-project-Pooria4484/issues/10) |

---

## 📋 Project Board

All sprint progress and tasks are tracked via this GitHub Project board:  
🔗 [aesd-course-project-board-final](https://github.com/Pooria4484/aesd-course-project-board-final)
```