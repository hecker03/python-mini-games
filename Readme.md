# 🐢 Turtle Crossing Game

A simple Python arcade game built using the `turtle` graphics module.  
The player controls a turtle that must cross a busy road while avoiding moving cars. Each successful crossing increases the level and speed of the cars.

---

## 🎮 Gameplay

- Use the **Up Arrow key** ⬆️ to move the turtle forward.  
- Dodge the oncoming cars moving from right to left.  
- When you reach the top of the screen, you level up — cars move faster, and your score increases.  
- The game ends when the turtle collides with a car.  

---

## 🧩 Project Structure



turtle-crossing/ \n
│
├── main.py # Main game loop and screen setup.
├── player.py # Player (turtle) logic and movement.
├── car_manager.py # Car creation, movement, and speed logic.
└── scoreboard.py # Display and update of score and level.

---

## ⚙️ Requirements

- Python 3.7+
- `turtle` (comes pre-installed with Python)

No additional libraries are required.

---

## ▶️ How to Run

1. Clone or download this repository.
2. Open a terminal in the project folder.
3. Run the game:
   ```bash
   python main.py

