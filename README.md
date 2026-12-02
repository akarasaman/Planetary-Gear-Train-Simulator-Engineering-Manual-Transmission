# Planetary Gear Train Simulator

An interactive planetary gear train simulator featuring real-time
kinematics, gear visualization, and a simplified manual transmission
mode.

## Overview

This project is an interactive 2D planetary gear train simulator
designed to help users understand the mechanical principles and
rotational relationships of planetary gear systems.

It includes two operating modes:

-   **Engineering Mode** -- Explore gear kinematics by changing fixed
    members, input speeds, and gear geometry.
-   **Manual Car Mode** -- Experience a simplified manual transmission
    system using a planetary gear set.

## Features

### Engineering Mode

-   Real-time planetary gear animation
-   Adjustable sun gear and planet gear tooth counts
-   Adjustable number of planet gears
-   Automatic ring gear tooth calculation
-   Assembly condition checking
-   Configurable fixed members and input shafts
-   Real-time rotational speed calculations
-   Zoom and pan controls

### Manual Car Mode

-   Six selectable transmission states:
    -   1st Gear
    -   2nd Gear
    -   3rd Gear (Direct Drive)
    -   4th Gear (Overdrive)
    -   Neutral
    -   Reverse
-   Adjustable engine RPM using a throttle slider
-   Real-time gear ratio display
-   Estimated vehicle speed display
-   Keyboard controls for shifting and throttle input

## Planetary Gear Components

  Component            Description
  -------------------- --------------------------------------------
  Sun Gear (S)         Central external gear
  Planet Gears (P)     Gears revolving around the sun gear
  Ring Gear (R)        Internal gear surrounding the planet gears
  Planet Carrier (C)   Supports the planet gears

## Governing Equation

The simulator uses the fundamental planetary gear kinematic
relationship:

\[
Z_s(`\omega`{=tex}\_s-`\omega`{=tex}\_c)+Z_r(`\omega`{=tex}\_r-`\omega`{=tex}\_c)=0
\]

Where:

-   (Z_s): Sun gear tooth count
-   (Z_r): Ring gear tooth count
-   (`\omega`{=tex}\_s): Sun gear angular velocity
-   (`\omega`{=tex}\_r): Ring gear angular velocity
-   (`\omega`{=tex}\_c): Carrier angular velocity

The ring gear tooth count is calculated using:

\[ Z_r=Z_s+2Z_p \]

## Controls

  Input         Action
  ------------- ------------------------------
  Mouse Drag    Move the view
  Mouse Wheel   Zoom
  1--4          Select forward gears
  N             Neutral
  R             Reverse
  W / S         Increase / decrease throttle
  F             Toggle fullscreen

## Technologies

-   HTML5
-   CSS3
-   JavaScript
-   HTML Canvas API

No external libraries or dependencies are required.

## Running Locally

1.  Download or clone this repository.
2.  Open `index.html` in a modern web browser.
3.  Start exploring the planetary gear system.

## Disclaimer

The Manual Car Mode is a simplified educational model. Its transmission
configurations and vehicle speed calculations are illustrative and do
not represent a complete production automotive transmission.

## License

Add a `LICENSE` file if you choose to distribute this project under a
specific open-source license.
