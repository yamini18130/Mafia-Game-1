# Mafia-Game-1
A beginner-friendly, text-based Mafia game for 10 players, built in Python with Object-Oriented Programming. Roles (Villagers, Mafia, Police, Doctor) are assigned randomly, and the game runs through Night and Day phases — secret kills, saves, investigations, and voting — until either the Town or Mafia wins.
# 🕵️ Mafia Game (Console Version)

A beginner-friendly, text-based Mafia game for 10 players, built in Python with Object-Oriented Programming. Roles (Villagers, Mafia, Police, Doctor) are assigned randomly, and the game runs through Night and Day phases — secret kills, saves, investigations, and voting — until either the Town or Mafia wins.

This project was built to be easy to read, easy to modify, and a great learning project for anyone getting comfortable with Python classes, inheritance, and program flow.

---

## 📖 Description

Mafia is a classic social deduction game. In this console version:

- The computer randomly assigns 10 roles: 5 Villagers, 3 Mafia, 1 Police, and 1 Doctor.
- Each round has a **Night Phase** (secret actions) and a **Day Phase** (discussion and voting).
- The game automatically tracks who is alive, resolves the night's events, and checks for a winner after every round.

---

## ✨ Features

- 🎭 Random role assignment every game (5 Villagers, 3 Mafia, 1 Police, 1 Doctor)
- 🌙 Full Night Phase: Mafia kill, Doctor save, Police investigation
- ☀️ Full Day Phase: death announcements, living player list, and voting
- 🏆 Automatic win detection for both Town and Mafia
- 🎨 Colored terminal output (via `colorama`)
- 🎲 Random name generator if you don't want to type in real names
- 🔁 Replay option after each game
- ✅ Input validation so bad input won't crash the game
- 🧱 Clean separation between game logic and user interface, making it easy to swap the console interface for a GUI later

---

## 📁 Folder Structure

\```
Mafia-Game/
│
├── main.py            # Entry point - run this to play
├── game.py             # Game class - controls Night/Day phases & win logic
├── player.py            # Base Player class
├── roles.py             # Villager, Mafia, Doctor, Police classes
├── utils.py             # Helper functions (input validation, colors, names)
├── requirements.txt      # Python dependencies
├── README.md            # You are here
├── LICENSE              # MIT License
├── .gitignore            # Files Git should ignore
└── assets/              # Placeholder folder for future images/screenshots
\```

---

## 🛠️ Installation

1. **Clone the repository**
   \```bash
   git clone https://github.com/your-username/Mafia-Game.git
   cd Mafia-Game
   \```

2. **(Optional but recommended) Create a virtual environment**
   \```bash
   python -m venv venv
   source venv/bin/activate      # On Windows: venv\Scripts\activate
   \```

3. **Install dependencies**
   \```bash
   pip install -r requirements.txt
   \```

   > Note: The game will still run without `colorama` installed — it just won't have colored text.

---

## ▶️ How to Run

\```bash
python main.py
\```

You'll be asked whether you want to enter 10 custom player names or let the game generate random ones. Then the game plays automatically through Night and Day phases until a winner is decided.

---

## 📜 Rules of the Game

**Roles (10 players total):**

| Role      | Count | Team  |
|-----------|-------|-------|
| Villager  | 5     | Town  |
| Mafia     | 3     | Mafia |
| Police    | 1     | Town  |
| Doctor    | 1     | Town  |

**Night Phase**
1. The Mafia secretly choose one player to eliminate.
2. The Doctor secretly chooses one player to protect.
3. The Police secretly investigate one player and learn only: *"This player is Mafia"* or *"This player is Not Mafia."*
4. If the Doctor protects the Mafia's target, that player survives.

**Day Phase**
1. The game announces who died overnight (or that no one died).
2. Dead players are removed from the game.
3. The list of living players is shown.
4. All living players vote for someone to eliminate.
5. The player with the most votes is eliminated, and their role is revealed.

**Winning Conditions**
- 🏘️ **Town wins** if all Mafia members are eliminated.
- 🔪 **Mafia wins** if the number of Mafia is equal to or greater than the number of remaining Town members.

---

## 🚀 Future Improvements

- [ ] Add more roles (e.g. Bodyguard, Vigilante, Jester)
- [ ] Support for AI-controlled players with different difficulty levels
- [ ] Save game statistics (survivors, day count, winning team) to a file
- [ ] Add a graphical interface (Tkinter or a web front-end)
- [ ] Support custom numbers of players and roles
- [ ] Add unit tests for game logic

---

## 📸 Screenshots

*(Add screenshots or a terminal recording of gameplay here.)*

\```
assets/screenshot-1.png
assets/screenshot-2.png
\```

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
