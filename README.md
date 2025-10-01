# Design Patterns in Java

## Overview
This project demonstrates practical use cases of **Software Design Patterns** in Java. It covers:

- **Behavioral Patterns:** Observer, Strategy  
- **Creational Patterns:** Singleton, Factory  
- **Structural Patterns:** Adapter, Composite  

Each pattern is implemented with unique and real-world inspired examples to showcase understanding and practical application.

---

## Table of Contents
1. [Observer Pattern](#observer-pattern)  
2. [Strategy Pattern](#strategy-pattern)  
3. [Singleton Pattern](#singleton-pattern)  
4. [Factory Pattern](#factory-pattern)  
5. [Adapter Pattern](#adapter-pattern)  
6. [Composite Pattern](#composite-pattern)  

---

## Observer Pattern
**Scenario:** A smart fridge that notifies the user when items are running low.  
- `SmartFridge` → Subject  
- `User` → Observer  
- Demonstrates dynamic notification of state changes.

---

## Strategy Pattern
**Scenario:** A music player with multiple playback modes.  
- `PlaybackStrategy` → Interface  
- `NormalPlay`, `ShufflePlay`, `RepeatPlay` → Concrete strategies  
- `MusicPlayer` uses interchangeable strategies for different behaviors.

---

## Singleton Pattern
**Scenario:** Logging service for a cloud application.  
- Ensures a single global `Logger` instance is used across the application.

---

## Factory Pattern
**Scenario:** Drone creation for a smart delivery system.  
- `DroneFactory` creates different types of drones (`CargoDrone`, `SurveyDrone`) without exposing object creation logic.

---

## Adapter Pattern
**Scenario:** Connecting a new payment gateway with an old payment system.  
- `PaymentAdapter` allows the new system to communicate with the legacy system without modifying it.

---

## Composite Pattern
**Scenario:** Virtual file system with files and folders.  
- Treats individual `File` and `Folder` objects uniformly.  
- Demonstrates tree-like hierarchical structures.
