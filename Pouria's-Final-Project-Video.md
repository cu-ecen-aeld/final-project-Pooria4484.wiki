# Pouria's Final Project Video

This page provides an overview of Pouria Alaeinezhad's contribution to the AESD Final Project.

---

## 🎥 Video Outline

See [Final Project Demo Video](https://drive.google.com/...)

The video demonstrates:

- Yocto build setup and image generation for Raspberry Pi 3  
- Integration of custom kernel char driver (`/dev/syscmd`)  
- Implementation of Python MQTT client to receive and execute commands  
- Connecting to the Mosquitto broker and publishing test messages  
- Systemd service to auto-start the MQTT client on boot  
- End-to-end workflow: publish → execute → store in char device  

---

## ⚠️ Challenges

My most difficult challenges when implementing this project were:

- Integrating `meta-openembedded` and resolving Python package dependencies  
- Debugging recipe errors and licensing issues in custom layers  
- Ensuring correct systemd service startup inside Yocto image  

---

## 💡 Lessons Learned

The most important topics I learned from this project were:

- Yocto layer creation and recipe integration  
- Using systemd to manage embedded services  
- Writing and testing Linux char drivers  
- Building end-to-end embedded solutions with both kernel and userspace components  
