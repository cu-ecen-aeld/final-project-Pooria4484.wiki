#  Project Schedule - System Command Executor via MQTT

This project is organized into 3 sprints, following a logical progression from driver development to MQTT integration and final testing/documentation.

---

##  Sprint Overview

| Sprint   | Focus Area                                      | Status       |
|----------|--------------------------------------------------|--------------|
| Sprint 1 | Char driver setup with ioctl & llseek           | In Progress |
| Sprint 2 | MQTT Python app & integration with char driver  |  Not Started |
| Sprint 3 | Testing, optimization, final documentation       |  Not Started |

---

##  Sprint 1 – Char Driver Core Functionality

### Goals:
- Initialize `/dev/syscmd` character device
- Implement `write` and `read` operations
- Implement circular buffer to store last 10 commands
- Add `llseek` support to seek within command history
- Implement `AESDCHAR_IOCSEEKTO` using `unlocked_ioctl`
- Integration and test within Raspberry Pi 3 via Yocto

---

### 🔗 Related Issues

| Issue | Description | Link |
|-------|-------------|------|
| #1 | Implement initial char driver `/dev/syscmd` with write/read | [#1](https://github.com/cu-ecen-aeld/final-project-Pooria4484/issues/1) |
| #2 | Add llseek support to navigate command history | [#2](https://github.com/cu-ecen-aeld/final-project-Pooria4484/issues/2) |
| #3 | Implement AESDCHAR_IOCSEEKTO ioctl interface | [#3](https://github.com/cu-ecen-aeld/final-project-Pooria4484/issues/3) |
| #4 | Integrate driver into Yocto build for RPi3 | [#4](https://github.com/cu-ecen-aeld/final-project-Pooria4484/issues/4) |
| #5 | Test driver manually on Raspberry Pi 3 | [#5](https://github.com/cu-ecen-aeld/final-project-Pooria4484/issues/5) |

---

## Project Board

All sprint progress and tasks are tracked via this GitHub Project board:  
 [aesd-course-project-board-final](https://github.com/Pooria4484/aesd-course-project-board-final)

---

## Sprint 2 – MQTT Python App

(Planned for later – not started)

## Sprint 3 – Final Tests & Documentation

(Planned for later – not started)
