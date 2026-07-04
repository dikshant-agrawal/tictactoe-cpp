# TicTacToe — C++ with an Unbeatable AI

Console TicTacToe with a defensive computer player that never loses, built with a fully polymorphic player hierarchy.

## What it does
Plays TicTacToe in three modes — Human vs Computer, Computer vs Computer, and Human vs Human — with a computer opponent using defense-first heuristics (it detects and blocks winning rows, columns, and diagonals before pursuing its own).

## Features
- Class hierarchy: `TicTacToeBoard`, `TicTacToePlayer` → `HumanPlayer` / `ComputerPlayer`, `TicTacToeConsoleView`
- Static & dynamic polymorphism
- Never-losing defensive AI
- Screen abstraction ready for a future GUI
- Doxygen documentation and UML diagrams

## Tech stack
C++ (C++17), Doxygen, Eclipse CDT project.

## Build & run
```bash
g++ -std=c++17 myCode/*.cpp -o tictactoe
./tictactoe
```

