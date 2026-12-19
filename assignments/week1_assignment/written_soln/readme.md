# Stock Exchange Games: Week 2 Assignment

**Intermediate Game Theory**
Indian Game Theory Society, IIT Kanpur

## Repository structure

```
game-theory-week2/
├── README.md                      <- assignment statement (this file)
├── solutions/
│   └── README.md                  <- upload the solution PDF (Q1-Q3) here
└── python/
    ├── q4_nash_equilibria.py      <- Question 4 code
    └── q5_games.py                <- Question 5 coded
```

| Question | Type | Where the answer goes |
|----------|------|-----------------------|
| Q1 | Theory | `solutions/` (PDF) |
| Q2 | Theory | `solutions/` (PDF) |
| Q3 | Theory | `solutions/` (PDF) |
| Q4 | Python | `python/q4_nash_equilibria.py` |
| Q5 | Python / analysis | `python/q5_games.py` |

---

## Theory Questions (solve in the PDF)

### Question 1

Two candidates, A and B, are competing for office. There are an odd number of citizens, each of whom must vote for either candidate A or candidate B. Abstention is not allowed. The candidate who receives the majority of votes wins the election. Since the total number of citizens is odd, a tie is impossible.

A majority of the citizens prefer candidate A to win, while the remaining citizens prefer candidate B to win.

Model this situation as a strategic game by specifying the following:

- **Players:** The citizens.
- **Actions:** Each citizen can vote for either candidate A or candidate B.
- **Preferences:** All citizens are indifferent between action profiles in which candidate A receives a majority of votes. Similarly, all citizens are indifferent between action profiles in which candidate B receives a majority of votes. A majority of citizens prefer the former outcome, while the remaining citizens prefer the latter outcome.

**Find all Nash Equilibria of this game.**

### Question 2

Each of $n$ individuals must decide whether or not to contribute a fixed amount towards the provision of a public good. The public good is provided if and only if at least $k$ individuals contribute, where $2 \leq k \leq n$. If the public good is not provided, the contributions made by individuals are not refunded.

Each individual ranks the possible outcomes, from most preferred to least preferred, as follows:

1. The public good is provided, and the individual does not contribute.
2. The public good is provided, and the individual contributes.
3. The public good is not provided, and the individual does not contribute.
4. The public good is not provided, and the individual contributes.

Model this situation as a strategic game by specifying the players, their available actions, and their preferences. **Find all pure-strategy Nash Equilibria of the game.**

### Question 3

Each of three individuals simultaneously announces an integer between 1 and $K$, inclusive. If all three announced integers are different, the individual whose announced integer is closest to two-thirds of the average of the three announced integers wins \$1.

If two or more individuals announce the same integer, the \$1 prize is divided equally among those individuals whose announced integers are closest to two-thirds of the average of the three announced integers.

Answer the following:

- **(a)** Is there any integer $k$ such that the action profile $(k, k, k)$, in which all three individuals announce the same integer, is a Nash Equilibrium? Justify your answer.
- **(b)** Are there any other action profiles that constitute a Nash Equilibrium? Explain your reasoning.

---

## Python Questions

### Question 4

Write a Python program to identify all pure-strategy Nash Equilibria of a two-player game represented by a payoff matrix. Consider the following game:

| Player 1 \ Player 2 | L | R |
|---|---|---|
| **U** | (3, 2) | (1, 4) |
| **D** | (2, 1) | (4, 3) |

- **(a)** Write a function that accepts a 2 × 2 payoff matrix.
- **(b)** Implement a procedure to identify Player 1's best response for each column.
- **(c)** Implement a procedure to identify Player 2's best response for each row.
- **(d)** Identify all cells where both players are simultaneously playing best responses.
- **(e)** Print all pure-strategy Nash Equilibria.
- **(f)** Test your function on the following games from the lectures: (i) Prisoner's Dilemma, (ii) Battle of the Sexes, (iii) Stag Hunt, and (iv) Matching Pennies.
- **(g)** Explain why your algorithm may return no pure-strategy Nash Equilibrium for some games.

### Question 5

**Game A: Prisoner's Dilemma**

| P1 \ P2 | Q | F |
|---|---|---|
| **Q** | (2, 2) | (0, 3) |
| **F** | (3, 0) | (1, 1) |

**Game B: Battle of the Sexes**

| P1 \ P2 | B | S |
|---|---|---|
| **B** | (2, 1) | (0, 0) |
| **S** | (0, 0) | (1, 2) |

**Game C: Stag Hunt**

| P1 \ P2 | S | H |
|---|---|---|
| **S** | (3, 3) | (0, 2) |
| **H** | (2, 0) | (2, 2) |

- **(a)** Find all pure-strategy Nash Equilibria in each game.
- **(b)** Identify the game in which both players have a dominant strategy.
- **(c)** Identify the games with multiple pure-strategy Nash Equilibria.
- **(d)** In which game is coordination necessary to achieve the mutually preferred outcome?
- **(e)** Explain why the existence of a Nash Equilibrium does not imply that the outcome is socially optimal.
- **(f)** Prepare a comparison table with the following columns: Game; Dominant strategies; Number of pure Nash Equilibria; Whether cooperation is beneficial; Main strategic challenge.

---

## Running the code

```bash
python python/q4_nash_equilibria.py
python python/q5_games.py
```

Requires Python 3.8+. No external libraries needed unless you add them.
