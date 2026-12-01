# Cabine de Fotos Duo

Web application for real-time synchronous photo capture between two users via private rooms, featuring automatic generation of customizable 2x6" photo strips.

**Live Demo:** [cabinedefotos-364fb.web.app](https://cabinedefotos-364fb.web.app/)

<img width="1024" height="572" alt="image" src="https://github.com/user-attachments/assets/16a0aaeb-8675-473c-b31b-127d49e09ffe" />


---

## Overview

**Cabine de Fotos Duo** solves the challenge of remote joint photo capture, allowing a host to create a session and share a 6-character alphanumeric code with a guest. The application synchronizes camera triggers and compiles the captures into a downloadable photo strip.

## Key Features

* **Room Management:** Private session creation (Host) and instant access via a unique 6-character code (Guest).
* **Synchronous Capture:** Timer coordination and remote shutter trigger between participants connected to the same room.
* **Visual Composition (2x6"):** Real-time preview and automatic assembly of photos in the classic photo booth strip format.
* **Frame Customization:** Selection of themes, graphic patterns, and automatic date stamping on the final strip.
* **Local Export:** Direct generation and download of the final image in the browser without external server processing.

## Architecture and Technologies

* **Front-end:** HTML5, CSS3, JavaScript (ES6+)
* **Graphics Processing:** HTML5 Canvas API for image manipulation, grid composition, and final strip rendering
* **Media and Communication:** WebRTC / MediaDevices API for camera access and video stream handling
* **Infrastructure and Hosting:** Firebase Hosting and real-time state synchronization

## Project Structure

* `index.html` - Main application structure and room interface
* `404.html` - Redirect page for invalid routes
* `firebase.json` - Firebase Hosting deployment configurations and rules
* `logo.png` - Application visual identity
* `preview.jpg` - Demonstration image for documentation

## Local Setup

1. Clone the repository: `git clone https://github.com/Supra0811/cabinedefotos.git`
2. Navigate to the project directory: `cd cabinedefotos`
3. Start a local HTTP server (required for camera / `MediaDevices API` permissions): `npx serve .`

## Author

**João Pedro Fonseca Faria**
* GitHub: [@Supra0811](https://github.com/Supra0811)
* Contact: joao.pedro.fonseca.faria@gmail.com
