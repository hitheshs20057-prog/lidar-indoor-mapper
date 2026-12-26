# LiDAR Indoor Mapper

A locally hosted web dashboard that maps an indoor space live, using an RPLidar A8, SLAM and a camera. It is groundwork for autonomous mobile robots that need to understand their surroundings.

![Dashboard showing a live 2D map of the rooms, the path walked and the mapping statistics](images/dashboard-live-map.jpg)

## Demo video

[Watch the demo on LinkedIn](https://www.linkedin.com/posts/hithesh-s-b16795414_autonomousrobotics-lidar-3dmapping-ugcPost-7537452261988442112-EX6H/)

## What it does

- **Real-time LiDAR mapping:** scans the surroundings and builds a live 2D occupancy map
- **Path and position tracking:** shows the path travelled and the current position and heading on the map
- **Camera view:** shows a live camera feed beside the map
- **Camera-based 3D reconstruction:** uses camera data to build a 3D view of the environment
- **Map controls:** stop, resume, reset and save a map
- **Map export:** PNG, PGM and YAML, or all of them as a ZIP

## Results from the demo run

| Measurement | Value |
|---|---|
| Area explored | 21.6 m² |
| Distance travelled | 17.22 m |
| Scans | 1,513 |
| Time | 3 min 22 s |
| Scan-match quality | 81% |

These are the readings shown on the dashboard in the photo above. The LiDAR was carried by hand at walking pace.

## Hardware

| Part | Purpose |
|---|---|
| RPLidar A8 | 360° distance scanning |
| Logitech Brio 100 webcam | Live camera view and 3D reconstruction |
| Laptop | Runs the mapping and the web dashboard |

![RPLidar sensor held in front of the live map](images/rplidar-sensor.jpg)

![Logitech Brio 100 webcam used for the camera view](images/camera-brio-100.jpg)

## How it works

```mermaid
flowchart LR
    A[RPLidar A8] --> B[SLAM]
    B --> C[2D occupancy map]
    B --> D[Position and path]
    E[Camera] --> F[Live view and 3D reconstruction]
    C --> G[Local web dashboard]
    D --> G
    F --> G
    G --> H[Export PNG, PGM, YAML]
```

## Next steps

- Mount the sensors on a mobile robot
- Use the saved maps for autonomous navigation

## Skills used

LiDAR interfacing, SLAM, ROS 2, computer vision, sensor integration and web dashboard development.

## Author

**Hithesh S**, Electrical and Electronics Engineering student, Bengaluru
[LinkedIn](https://www.linkedin.com/in/hithesh-s-b16795414/)
