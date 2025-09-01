Pomodoro Timer (using time library)

This is a simple Pomodoro timer written in Python, using the built-in time library to perform countdowns with a short break between sessions.


---

Project Overview

When the program starts, it prints:
"Welcome to the Pomodoro Timer"

The program asks the user to enter the number of minutes.

It converts the minutes into seconds.

During the countdown:

It calculates both minutes and remaining seconds.

It displays them neatly while counting down.


After each countdown:

The program takes a 3-second break before finishing or restarting.




---

Requirements

Python 3.x

The time library (comes pre-installed with Python, no extra installation needed)



---

How to Run

1. Run the program with:

python pomodoro.py


2. Enter the number of minutes when prompted.


3. The program will start counting down and display:

Minute: X | Second: Y


4. After the countdown finishes, it will pause for 3 seconds before ending or restarting.




---

Example Output

Welcome to the Pomodoro Timer
Enter number of minutes: 1
Minute: 0 | Second: 59
Minute: 0 | Second: 58
...
Minute: 0 | Second: 0
Break for 3 seconds...


---
