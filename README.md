# Hardware Foundations Project

## Hardware Execution Analysis of a Video Streaming Application

---

## Project Overview

This project presents a hardware-level analysis of how a desktop computer executes a video streaming application, from application launch to smooth Full HD (1080p) video playback. The report demonstrates the interaction between key hardware components and explains how data moves through the system during execution.

The objective is to provide a clear understanding of CPU execution, memory usage, storage access, GPU acceleration, and common hardware performance bottlenecks.

---

## System Configuration

| Hardware Component | Specification       |
| ------------------ | ------------------- |
| **CPU**            | Quad-Core Processor |
| **Memory (RAM)**   | 16 GB               |
| **Storage**        | 512 GB SSD          |
| **Graphics**       | Dedicated GPU       |
| **Input Devices**  | Keyboard, Mouse     |
| **Output Devices** | Monitor, Speakers   |

---

## Project Objectives

The project demonstrates the ability to:

* Explain the role of the CPU, RAM, CPU Cache, SSD, and GPU during application execution.
* Describe how data moves between hardware components throughout video playback.
* Explain how software instructions are executed by the CPU.
* Illustrate the importance of GPU acceleration and parallel processing.
* Identify common hardware bottlenecks and recommend suitable improvements.

---

## Project Workflow

```text
Application Launch
        │
        ▼
Load Application from SSD
        │
        ▼
Copy Program into RAM
        │
        ▼
CPU Executes Instructions
        │
        ▼
Load Video from SSD
        │
        ▼
GPU Decodes & Renders Frames
        │
        ▼
Monitor Displays Video
        │
        ▼
Audio Output to Speakers
```

---

## Project Deliverables

| Section                  | Description                                                                        |
| ------------------------ | ---------------------------------------------------------------------------------- |
| **Hardware Components**  | Explains the role of CPU, RAM, Cache, SSD, and GPU.                                |
| **Data Movement**        | Describes how data flows between SSD, RAM, CPU, Cache, GPU, Monitor, and Speakers. |
| **Software Execution**   | Explains the Fetch–Decode–Execute cycle and instruction execution.                 |
| **GPU Acceleration**     | Describes parallel processing and GPU responsibilities during video playback.      |
| **Hardware Bottlenecks** | Identifies performance limitations and suggests hardware improvements.             |
| **Data Flow Diagram**    | Visual representation of hardware communication during execution.                  |

---

## Hardware Components Covered

| Component     | Primary Responsibility                                                      |
| ------------- | --------------------------------------------------------------------------- |
| **CPU**       | Executes instructions and coordinates system operations.                    |
| **RAM**       | Temporarily stores running applications and active data.                    |
| **CPU Cache** | Provides the CPU with fast access to frequently used data and instructions. |
| **SSD**       | Permanently stores the operating system, applications, and video files.     |
| **GPU**       | Accelerates video decoding and renders frames for display.                  |



