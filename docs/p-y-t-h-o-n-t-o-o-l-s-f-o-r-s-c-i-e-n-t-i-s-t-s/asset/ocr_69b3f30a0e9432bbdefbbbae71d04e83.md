```
10. In [1]: words = ['age', 'moody', 'knock', 'adder', 'project', 'stoop',
'blubber']

In [2]: for word in words:
    ...:     middle = int(len(word) / 2)
    ...:     print(word[middle])

g
o
o
d
j
o
b
```

```
11. import random

answer = random.randint(1, 100)
guess = int(input("Guess a number between 1 and 100: "))
attempts = 1

while guess != answer:
    if guess > answer:
        print("You guessed too high.")
    else:
        print("You guessed too low.")
    guess = int(input("Guess again: "))
    attempts += 1

print("\nYou got it!")
print(f"It only took you {attempts} tries.")
```

```
12. import random

fortunes = ["Dogogone it, people LIKE you!",
    'You will learn a new coding skill today.',
    'You are a quick learner!',
    'Your wisdom makes you superior to others.']

misfortunes = ["Your eyes are like pools. Cesspools.",
    'Your ears are like flowers. Cauliflowers.',
    'Your breath would kill a thousand camels.',
    "Run up an alley and holler fish!"]

print("""
0 - Quit
1 - A fortune cookie
2 - A misfortune cookie
""")

while True:
    choice = input('choose a number from the menu: ')
    if choice.isdigit():
        choice = int(choice)
```