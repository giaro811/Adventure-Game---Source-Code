# Adventure-Game---Source-Code
# adventure_game.py
# A simple text-based adventure game

def start_game():
    print("Welcome to the Adventure Game!")
    name = input("What is your name, explorer? ")
    print(f"Good luck, {name}! Your quest is to find the legendary treasure.")
    
    while True:
        print("\nYou stand at a crossroads.")
        print("1. Enter the dark forest")
        print("2. Explore the mysterious cave")
        choice = input("Choose 1 or 2: ")

        if choice == "1":
            forest_path()
            break
        elif choice == "2":
            cave_path()
            break
        else:
            print("Invalid choice. Try again.")

def forest_path():
    print("\nYou enter the forest. It is quiet and eerie.")
    print("1. Follow the river")
    print("2. Climb a tree to look around")
    choice = input("Choose 1 or 2: ")

    if choice == "1":
        print("You follow the river and find the treasure. You win!")
        end_game()
    elif choice == "2":
        print("You fall from the tree and lose the game.")
        end_game()
    else:
        print("Invalid choice. Try again.")
        forest_path()

def cave_path():
    print("\nYou enter the cave. It is dark and cold.")
    print("1. Light a torch")
    print("2. Walk in the dark")
    choice = input("Choose 1 or 2: ")

    if choice == "1":
        print("The torch reveals a hidden passage to the treasure. You win!")
        end_game()
    elif choice == "2":
        print("You get lost in the dark and lose the game.")
        end_game()
    else:
        print("Invalid choice. Try again.")
        cave_path()

def end_game():
    choice = input("Do you want to play again? (yes/no): ").lower()
    if choice == "yes":
        start_game()
    else:
        print("Thanks for playing!")

# Start the game
start_game()
