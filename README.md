# Cosmic Struggle Prototype

**Cosmic Struggle Prototype** is my second game dev project. It’s my first real C++ project, and also my first time going deeper into **Object Oriented Programming**.

This was built with **raylib**, and I designed the core of the project’s “feel” by writing a custom **physics engine** based on **mathematical vectors and forces**.

## What I built

- A playable action game loop (player, movement, projectiles, and enemies)
- Physics using vectors + forces
  - Gravity
  - Recoil (gun shots push the player back using direction vectors)
  - Basic circle collision checks for gameplay interactions
- Multiple enemies and a bigger boss challenge

## Tech stack

- **C++**
- **raylib**
- Custom game logic (implemented in the project sources inside the `gameDev Files/.../src` folders)

## Why it mattered (late upload story)

This project was a really good challenge and a great way to apply what I learned in classes directly into a real system.

The way I handled vectors/forces here directly helped me in later projects, especially when I started working on **Cosmic Struggle** as a bigger build.

## How to explore it

- Start by looking at the `gameDev Files/CEP GameDev easy/src` and `gameDev Files/CEP GameDev hard/src` code
- `main.cpp` shows the main gameplay loop and how the vector/physics logic ties into movement, bullets, and collisions
