Welcome to the rock-paper-game- wiki!
import random


def get_choices():
  player_choice = input("Enter the choice (rock,paper,scissors) :")
  option = ["rock", "paper", "scissors"]
  computer_choice = random.choice(option)
  choice = {"player": player_choice, "computer": computer_choice}
  return choice


def check_win(player, computer):
  print(f"you choice {player},computer chose {computer}")
  if player == computer:
    return "Its a tie!"
  elif player == "rock":
    if computer == "scissors":
      return "Rock smased rock! you win"
    else:
      return "paper covers rock! You lose"
  elif player == "paper":
    if computer == "scissors":
      return "scissors smased paper! you lose"
    else:
      return "paper covers rock! You win"


choices = get_choices()
result = check_win(choices["player"], choices["computer"])
print(result)
