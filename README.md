# STM32 Smart Thermostat System

STM32-based temperature monitoring and automatic fan control system with DS18B20 sensor, LCD 16x2 display, button control, and Proteus simulation.

## Project Overview

This project implements a smart thermostat system using the **STM32F401CEU6** microcontroller.

The system reads temperature from a **DS18B20 digital sensor**, displays real-time data on a **16x2 LCD**, and automatically controls a fan based on a user-defined temperature threshold.

It was developed as an Embedded System Programming final project.

## Main Features

- Real-time temperature monitoring
- DS18B20 1-Wire sensor interface
- LCD 16x2 display interface
- SET, UP, and DOWN button control
- Adjustable temperature threshold
- Automatic fan ON/OFF control
- Non-blocking Finite State Machine design
- Proteus simulation included

## Hardware Blocks

| Block | Main Components |
|---|---|
| Microcontroller | STM32F401CEU6 |
| Temperature Sensor | DS18B20 |
| Display | LCD 16x2 |
| User Input | Push Buttons |
| Output Control | Fan / Motor Driver |
| Simulation | Proteus |

## Firmware Architecture

The firmware is organized into application and low-level driver layers:

```text
Application Layer
│
├── APP
│   └── app_thermostat
│
├── BSP Layer
│   ├── bsp_gpio
│   ├── bsp_delay
│   ├── bsp_ds18b20
│   └── bsp_lcd
│
├── Core
│   └── main.c
│
└── STM32 Drivers
