# XPOD

XPOD is a six-legged walking robot built for Principles of Integrated Engineering (PIE) at Olin College, Fall 2026. It's wirelessly controlled, battery powered, and streams live camera video back to the person driving it. We built it as a first step toward a robot that can cross rough terrain after a disaster to look for trapped people.

This folder holds the project website. The robot's code is in [avani-patil07/xpod_pie_final](https://github.com/avani-patil07/xpod_pie_final).

## How it works
- **Mechanical:** a plywood base and six 3D-printed legs, each moved by three 40 kg servos.
- **Electrical:** a 3S LiPo battery feeds three 5 V buck converters for the servos, plus a fuse and a main switch. A Raspberry Pi 3 B and an Arduino Mega 2560 ride on the base.
- **Software:** a laptop reads keyboard or joystick input and sends it over Wi-Fi (UDP) to the Raspberry Pi. The Pi works out a tripod gait and solves the inverse kinematics for each leg, then sends servo angles over USB serial to the Arduino, which drives the servos. The Pi also streams camera video back to the laptop. We tried every new movement in simulation before running it on the robot.

The website has a page for each subsystem, the full parts list, the project timeline, and photos and videos.

## Team
| Name | Role |
|---|---|
| Benjamin Rha | Project manager, mechanical lead |
| Sofia Ramos | Mechanical |
| Avani Patil | Electrical, software, integration |
| Tan Vu | Electrical, software, integration |
| Yoh Morita | Electrical, software, integration |

## Viewing the site
Open `index.html` in a browser. To edit the site, see [GUIDE.md](GUIDE.md).
