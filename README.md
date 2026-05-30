## 21 Number Game 

A strategic number‑picking game where you play against the computer.  
Players take turns choosing **1 to 3 consecutive numbers**, and whoever is forced to say **21 loses**.

This project demonstrates input validation, game logic, turn‑based flow, and a simple winning strategy implemented in Python.

##  What This Game Does

This is a console‑based version of the classic **21 Number Game**:

- You and the computer take turns saying numbers.
- Each turn, a player chooses **1, 2, or 3 consecutive integers**.
- The numbers must always be consecutive.
- Whoever ends up saying **21** loses the game.
- You can choose to go **first (F)** or **second (S)**.
- The computer uses a **perfect strategy** to try to force you to lose.

##  Game Logic Summary

###  Key Rules
- Players must enter **1–3 numbers** each turn.
- Numbers must be **strictly consecutive**.
- If you break the rule → **you instantly lose**.
- If you say **21** → **you lose**.
- If the computer reaches **20**, you lose on the next turn.

###  Computer Strategy
The computer always tries to force the sequence to land on:
