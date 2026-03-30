# Rock-paper-scissors-project
import random

def play_game():
    options = ["rock", "paper", "scissors"]
    print("--- Rock Paper Scissors Game ---")
    
    user_choice = input("Choose rock, paper, or scissors: ").lower()
    computer_choice = random.choice(options) # Picks one randomly

    print(f"You chose: {user_choice}")
    print(f"Computer chose: {computer_choice}")

    # Determining the winner
    if user_choice == computer_choice:
        print("It's a tie!")
    elif (user_choice == "rock" and computer_choice == "scissors") or \
         (user_choice == "paper" and computer_choice == "rock") or \
         (user_choice == "scissors" and computer_choice == "paper"):
        print("You win!")
    else:
        print("Computer wins!")

if __name__ == "__main__":
    play_game()

