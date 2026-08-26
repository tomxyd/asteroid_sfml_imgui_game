# geometry Wars-Style Arena Shooter (SFML + IMGUI)

A fast‑paced, arcade‑inspired twin‑stick shooter built with SFML, ImGui, and a lightweight custom ECS‑style architecture. This project demonstrates my ability to design gameplay systems, build engine‑level tooling, and ship a complete, polished prototype suitable for professional review.

## Project Overview
The game is a modern reinterpretation of Geometry Wars.

## Rendering & Effects
- SFML-based rendering pipeline


## Tools & Debugging
- Integrated ImGui debug overlay
- Ability to toggle on and off Components
- Entity Manager inspection


## Architecture
The project uses a basic version of ECS principles:
- Entity: ID-based game objects
- Components: Input, Transform, Score, LifeSystem, Collision, Shape rendering
- Systems: Mostly handled in the game class

## Tech Stack
- Rendering: SFML
- UI / Debug Tools: ImGui  + ImGui-SFML
- Language: C++17
- Build System: CMake
- Assets: Procedurally built with parameters in a config file

