# Welcome to micropython-firebase (BETA-do not use)

micropython-firebase is a Google Firebase module based on [REST API](https://firebase.google.com/docs/reference/rest) for Micropython.

Officially supported MicroPython ports:
- [ESP32](https://github.com/micropython/micropython/tree/master/ports/esp32)

This module supports the firebase _realtime database_ and _authentication_ yet.

REST API support:

- [x] Authentication and User Management
- [x] Realtime Database

A full list of supported features

Realtime Database

|feature|module version|
|-|-|

|feature|minimal|basic|advanced|
|-|-|-|-|
|get|✔️|✔️|✔️|
|put|✔️|✔️|✔️|
|delete|✔️|✔️|✔️|
|patch||✔️|✔️|
|addto|||✔️|
|getfile|||✔️|

Authentication and User Management

|feature|module version|
|-|-|

|feature|basic|advanced|
|-|-|-|
|selauth 🌐|✔️|✔️|
|desauth 🌐|✔️|✔️|
|clear 🌐|✔️|✔️|
|sign_in_ep|✔️|✔️|
|send_password_reset_email||✔️|
|sign_up_ep||✔️|
|sign_in_anonym||✔️|
|verify_password_reset_code||⚠️|
|confirm_password_reset||⚠️|
|change_email||✔️|
|change_password||✔️|

⚠️ ...untested or not complete
🌐 ...changes the type of access to the Realtime Database