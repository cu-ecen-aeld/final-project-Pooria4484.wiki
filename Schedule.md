# 🗓️ Project Schedule - System Command Executor via MQTT

This project is organized into 3 sprints, following a logical progression from driver development to MQTT integration and final testing/documentation.

---

## 📅 Sprint Overview

| Sprint   | Focus Area                                      | Status       |
|----------|--------------------------------------------------|--------------|
| Sprint 1 | Yocto setup and base image build for RPi3        | ✅ Completed  |
| Sprint 2 | MQTT Python app & integration with char driver   | 🔄 In Progress |
| Sprint 3 | Testing, optimization, final documentation       | ⏳ Not Started |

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

## 🚧 Sprint 2 – MQTT Python App

### Goals:
- Implement basic MQTT client in Python
- Handle system command messages (e.g., `CMD:ls /etc`)
- Integrate with `/dev/syscmd` driver
- Test end-to-end publish/execute/response workflow

### 🔗 Related Issues

| Issue | Description | Link |
|-------|-------------|------|
| #7 | Implement initial MQTT client and test broker connection | [#7](https://github.com/cu-ecen-aeld/final-project-Pooria4484/issues/7) |

---

## ⏳ Sprint 3 – Final Testing & Documentation

(Planned for later – not started)

---

## 📋 Project Board

All sprint progress and tasks are tracked via this GitHub Project board:  
🔗 [aesd-course-project-board-final](https://github.com/Pooria4484/aesd-course-project-board-final)
