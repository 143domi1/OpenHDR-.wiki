# 🌈 OpenHDR++  
**Linux-native dynamic HDR enhancement engine inspired by Dolby Vision**

---

## 📖 About This Project

**OpenHDR++** is an open-source, platform-native system for real-time HDR metadata enhancement on Linux. It uses Python + MPV + OpenCV to generate and apply scene-based metadata overlays to video content, emulating and improving upon Dolby Vision features—without proprietary code.

> ⚠️ Experimental Alpha Release. Expect bugs. Contributions welcome!

---

## ✅ Summary: One-Line Quick Install

Just copy and paste the command for your distro to get started:

### ✅ Ubuntu / Linux Mint / Debian
`sudo apt update && sudo apt install mpv python3 python3-pip git -y && pip3 install opencv-python numpy && git clone https://github.com/yourusername/openhdrpp.git && cp openhdrpp/player/mpv_openscript.lua ~/.config/mpv/scripts/`

### ✅ Fedora

`sudo dnf install mpv python3 python3-pip git -y && pip3 install opencv-python numpy && git clone https://github.com/yourusername/openhdrpp.git && cp openhdrpp/player/mpv_openscript.lua ~/.config/mpv/scripts/`

###  ✅ Arch Linux / Manjaro

`sudo pacman -Syu --noconfirm && sudo pacman -S mpv python python-pip git --noconfirm && pip install opencv-python numpy && git clone https://github.com/yourusername/openhdrpp.git && cp openhdrpp/player/mpv_openscript.lua ~/.config/mpv/scripts/`

###  ✅ openSUSE (Leap / Tumbleweed)

`sudo zypper refresh && sudo zypper install mpv python3 python3-pip git -y && pip3 install opencv-python numpy && git clone https://github.com/yourusername/openhdrpp.git && cp openhdrpp/player/mpv_openscript.lua ~/.config/mpv/scripts/`

## 🧰 Manual Installation
### 1. Clone the Repository

`git clone https://github.com/yourusername/openhdrpp.git`
`cd openhdrpp`

### 2. Install Dependencies

Install:

    MPV

    Python 3 & pip

    Python libraries: opencv-python, numpy

### Example for Ubuntu:

`sudo apt install mpv python3 python3-pip`
`pip3 install opencv-python numpy`

### 3. Install MPV Script

`mkdir -p ~/.config/mpv/scripts`
`cp player/mpv_openscript.lua ~/.config/mpv/scripts/`

### 4. Generate HDR Metadata

`cd tools`
`python3 openhdr_generate.py ../yourvideo.mp4`

This will generate:

`metadata/yourvideo.mp4.hdrmeta.json`

### 5. Play Video

`mpv ../yourvideo.mp4`

MPV will apply HDR adjustments using Lua + JSON metadata.

## ⚙️ System Compatibility
### Feature	Supported
OS	Linux (All distros)
Window Systems	Wayland, X11
Video Players	MPV
Python Version	3.8+

## 🧾 License
MIT License 

## 🤝 Contributions

Pull requests are welcome! Please include:

    A clear description

    Sample files or screenshots if applicable

    Tested platforms

## 🧠 Credits

Created by OpenHDR++ team and contributors
Idea based on open HDR systems and Dolby Vision behavior
No Dolby code or libraries used