# timber-game
A real-time 2D game built with C++ and SFML, featuring dynamic gameplay, collision handling, animations, and audio integration.

# 🌲 Timber Game (SFML C++)

A 2D arcade-style Timberman-inspired game built using C++ and SFML. The game features real-time gameplay where the player chops a tree, avoids branches, and races against time.

---

## 🎮 Gameplay

- Control a lumberjack to chop a tree
- Avoid falling branches by switching sides
- Earn points for each successful chop
- Time decreases continuously
- Game ends if:
  - You get hit by a branch
  - Time runs out

---

## ✨ Features

- Real-time game loop (input → update → render)
- Smooth animations (clouds, bee, moving log)
- Sound effects for chopping, death, and timeout
- Score tracking system
- Dynamic difficulty with increasing score
- Random branch generation

---

## 🛠️ Tech Stack

- Language: C++
- Library: SFML (Graphics, Audio, Window Handling)

---

## 📂 Project Structure

Timber/
│── Timber.cpp
│── graphics/
│   ├── background.png
│   ├── tree.png
│   ├── player.png
│   ├── cloud.png
│   ├── bee.png
│   ├── branch.png
│   ├── axe.png
│   └── log.png
│
│── sound/
│   ├── chop.wav
│   ├── death.wav
│   └── out_of_time.wav
│
│── font/
│   └── KOMIKAP_.ttf

---

## 🚀 How to Run

1. Install SFML on your system
2. Compile using a C++ compiler:

g++ Timber.cpp -o timber -lsfml-graphics -lsfml-window -lsfml-system -lsfml-audio

3. Run the game:

./timber

---

## 🎯 Controls

- Enter → Start Game
- Left Arrow → Chop Left
- Right Arrow → Chop Right
- Escape → Exit Game

---

## 📸 Screenshot

(Add your screenshot here)

Example:
![Game Screenshot](screenshot.png)

---

## 📌 Future Improvements

- Add levels or increasing difficulty
- Add background music
- Improve UI/UX
- Add high score system

---

## 👨‍💻 Author

Your Name  
GitHub: https://github.com/your-username

---

## ⭐ If you like this project

Give it a star on GitHub ⭐
