# ROCK-PAPER-SCISSOR
PYTHON CODE USING NUMPY GAMES
# Rock-Paper-Scissors using NumPy (with robust input handling)
try:
    import numpy as np
except ModuleNotFoundError:
    raise SystemExit("NumPy isn't installed. Run: pip install numpy")

name_map = {0: "Rock", 1: "Paper", 2: "Scissors"}

print(
    "Winning rules:\n"
    "Rock vs Paper -> Paper wins\n"
    "Rock vs Scissors -> Rock wins\n"
    "Paper vs Scissors -> Scissors wins\n"
)

def get_choice():
    while True:
        print("Enter your choice:\n1 - Rock\n2 - Paper\n3 - Scissors")
        s = input("Your choice: ").strip()
        if s in {"1", "2", "3"}:
            return int(s) - 1  # convert to 0,1,2
        print("Invalid choice! Please enter 1, 2, or 3.")

while True:
    user = get_choice()
    comp = np.random.randint(0, 3)  # 0..2
    print(f"User choice: {name_map[user]}")
    print(f"Computer choice: {name_map[comp]}")

    # Modular arithmetic: 0=tie, 1=user wins, 2=computer wins
    outcome = (user - comp) % 3
    if outcome == 0:
        print("<== It's a tie! ==>")
    elif outcome == 1:
        print("<== User wins! ==>")
    else:
        print("<== Computer wins! ==>")

    again = input("Play again? (Y/N): ").strip().lower()
    if again == "n":
        break

print("Thanks for playing!")
