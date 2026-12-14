# Hawk 2-A — Reusable Water-Propelled Rocket & Sloshing Mitigation

Technical overview of **Hawk 2-A**, a reusable rocket-glider designed and built by a 6-member aerospace engineering team for the **Euroavia – Airbus Sloshing Rocket Workshop 2025** (February – June 2025).

## Project Objective
The goal of the competition was to develop a lightweight, reusable launch vehicle capable of executing a vertical pressurized-water ascent and transitioning at apogee into a stable horizontal glide, while actively characterizing and mitigating liquid propellant sloshing instabilities during flight.

## Vehicle Specifications
* **Propulsion:** Pressurized water rocket operating at 10 bar.
* **Fuselage & Sloshing Tank:** 14 L central fuselage integrating a 1 L concentric internal sloshing tank.
* **Aerodynamics:** Spring-deployed variable-sweep wings (NACA 4412 airfoil) triggered at apogee for glide recovery.
* **Avionics & Guidance:** Embedded flight computer based on Arduino, an MPU6050 IMU (with Kalman filtering), and a BMP280 barometric altimeter.

## Engineering & Simulation Work
* **Multiphase Sloshing CFD (`ANSYS Fluent`):** Conducted transient Volume of Fluid (VOF) simulations comparing baffled vs. unbaffled cylindrical tank geometries across launch and glide phases to quantify fluid-induced forces and pitching moments.
* **Flight Dynamics & Trajectory (`MATLAB/Simulink` & `XFLR5`):** Extracted airfoil and wing polars in XFLR5 and coupled them into a 3-DOF flight dynamics model in MATLAB/Simulink to optimize ascent trajectory, apogee deployment timing, and glide stability.
* **Structural & Topology Optimization (`SolidWorks`):** Performed static Finite Element Analysis (FEA) and topology optimization on 3D-printed PETG-CF wing ribs and fiberglass composite surfaces, achieving a **53% weight reduction** while maintaining structural safety margins under deployment loads.
* **Active Attitude Control (`Arduino` / `C++`):** Implemented sensor fusion (Kalman-filtered IMU + barometer) for automated apogee detection and closed-loop PID stabilization during the glide phase.

## Tools & Software Stack
* **CFD & Aerodynamics:** ANSYS Fluent (VOF), XFLR5
* **CAD & Structural Analysis:** SolidWorks (CAD, Static FEA, Topology Optimization)
* **Flight Mechanics & Control:** MATLAB, Simulink, C++ (Arduino)
