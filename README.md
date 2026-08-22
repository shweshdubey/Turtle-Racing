# Turtle Racing

A simple **Python Turtle Racing Game** built to practice fundamental Python programming concepts and basic graphical programming.

The game allows the user to choose between **2 and 10 racers**. Each turtle is assigned a color and moves forward by a random distance during the race. The first turtle to reach the finish line is declared the winner.

## Features

* 2–10 turtle racers
* Randomly selected turtle colors
* Random movement for every racer
* Automatic winner detection
* Input validation
* Graphical racing interface using Python Turtle
* Winner displayed in the terminal
* No external Python packages required

## How the Game Works

The game follows these steps:

1. The user enters the number of racers.
2. The program validates the input.
3. Available turtle colors are shuffled randomly.
4. The required number of turtles is created.
5. Each turtle is positioned at the starting line.
6. Every turtle moves a random distance on each turn.
7. The program continuously checks their positions.
8. The first turtle to reach the finish line wins.
9. The winner's color is displayed in the terminal.

## Technologies & Concepts Used

* **Python 3**
* Python `turtle` module
* Python `random` module
* Functions
* `while` loops
* `for` loops
* Lists
* User input
* Conditional statements
* Input validation
* Random numbers
* Basic game logic
* Turtle graphics

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/shweshd/Turtle-Racing.git
```

### 2. Open the project folder

```bash
cd Turtle-Racing
```

### 3. Run the game

```bash
python main.py
```

On some systems, you may need:

```bash
python3 main.py
```

On Windows, you can also use:

```bash
py main.py
```

## How to Play

When the game starts, the terminal asks:

```text
Enter the number of racers (2 - 10):
```

Enter any number between **2 and 10**.

For example:

```text
Enter the number of racers (2 - 10): 5
```

A Turtle graphics window will open and the race will begin.

Each turtle moves a random distance, so the winner can be different every time.

After the race ends, the winner is displayed in the terminal:

```text
The winner is the turtle with color: blue
```

## Input Validation

The program only accepts numbers between **2 and 10**.

If you enter a non-numeric value:

```text
Enter the number of racers (2 - 10): hello
Input is not numeric... Try Again!
```

If you enter a number outside the allowed range:

```text
Enter the number of racers (2 - 10): 15
Number not in range 2-10. Try Again!
```

The program will continue asking until valid input is provided.

## Project Structure

```text
Turtle-Racing/
│
├── main.py
└── README.md
```

### `main.py`

Contains the complete Turtle Racing game, including:

* User input
* Input validation
* Turtle creation
* Turtle positioning
* Random movement
* Race logic
* Winner detection

### `README.md`

Contains the project documentation, features, setup instructions, gameplay instructions, and information about the project.

## Example

```text
Enter the number of racers (2 - 10): 4
```

The game creates four randomly selected turtle colors and starts the race.

After one turtle reaches the finish line:

```text
The winner is the turtle with color: green
```

The Turtle graphics window remains open after the race.

## What I Learned

This project helped me practice:

* Creating and calling functions
* Using `for` and `while` loops
* Working with lists
* Taking and validating user input
* Using conditional statements
* Generating random numbers
* Working with Python's built-in modules
* Creating graphical programs with Turtle
* Tracking objects inside a list
* Implementing basic game logic
* Detecting when a game condition is reached

## Future Improvements

Possible improvements for future versions:

* Add a visible finish line
* Display the winner inside the Turtle window
* Add a countdown before the race
* Add a replay option
* Add sound effects
* Add a scoreboard
* Allow users to choose turtle colors
* Add multiple race rounds
* Track the number of wins for each turtle
* Add different race tracks

## Author

**Shwesh Dubey**

This project was created as part of my journey learning **Python and software development**.
