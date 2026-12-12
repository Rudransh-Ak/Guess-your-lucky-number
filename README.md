# Guess-your-lucky-number

import random 

def play_game ():
    lucky_number = random.randint(1, 50)

    while True:
        user_num = int(input("Enter guess the lucky number :"))

        if user_num == lucky_number:
            print("Congratulations! You guessed the lucky number.")
            break

        elif user_num < lucky_number:
            print("Your guess is too low. Try again.")

        elif user_num > lucky_number:
            print("Your guess is too high. Try again.")

        else:
            print("Sorry, that's not the lucky number. Try again.")

    print("The lucky number was:", lucky_number)    


play_game()
