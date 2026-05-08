# UAV LiDAR Geospatial Engine

## Overview
The UAV LiDAR Geospatial Engine is an integrated research platform for quadcopter avionics simulation and high-density LiDAR (Light Detection and Ranging) data visualization. The project bridges MATLAB-based control theory with Python-driven geospatial data processing to analyze 3D environments.

## Core Engineering Modules

### 1. Quadcopter Avionics Simulation (MATLAB)
- **PID Control Architecture**: Implementation of high-fidelity PID controllers for attitude (Roll, Pitch, Yaw) and altitude (Z-dot) stabilization.
- **Kinematic & Dynamic Modeling**: 6-DOF (Degrees of Freedom) simulation of a 1.25kg quadcopter, including mass distribution, moment of inertia (Ixx, Iyy, Izz), and arm length geometry.
- **Flight Visualization**: Real-time 3D trajectory plotting and state-space telemetry monitoring (deg, m/s, altitude).

### 2. LiDAR Point Cloud Visualization (Python)
- **Spatial Processing**: Automated ingestion of large-scale LiDAR datasets (.csv) for coordinate-to-spatial mapping.
- **3D Point Cloud Generation**: High-resolution 3D scatter plotting utilizing NumPy and Matplotlib's 3D projection engines.
- **Depth Mapping**: Implementation of viridis-based color mapping for Z-axis depth perception and topographical analysis.

## Technical Stack
- **Control Engine**: MATLAB / Simulink
- **Data Engine**: Python 3.x, Pandas, NumPy
- **Visualization**: Matplotlib (3D Axes), MATLAB 3D Plotting
- **Simulation Parameters**: 100Hz sampling rate, real-time PID gain tuning.

## Project Structure
```
uav-lidar-geospatial-engine/
├── Dron_Matlab/             # Control theory and PID simulation
│   ├── lib/                 # Core math libraries
│   └── main.m               # Simulation entry point
└── Lidar_python/            # Geospatial data processing
    ├── Lidar.py             # Point cloud visualizer
    └── DATOS 1.csv          # Raw LiDAR telemetry
```

## License
Distributed under the MIT License.
