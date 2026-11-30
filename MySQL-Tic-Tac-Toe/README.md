# Tic-Tac-Toe in MySQL

## Overview
A two-player Tic-Tac-Toe game implemented entirely in MySQL. This project explores SQL beyond traditional data retrieval and analysis by using stored procedures, conditional logic, and database operations to implement interactive game mechanics.

## Features
- Interactive 3x3 game board represented by a database table
- Automatic player turn management
- Input validation and custom error messages
- Prevention of moves in occupied cells
- Detection of horizontal, vertical, and diagonal wins
- Tie detection and board reset functionality
- Test cases for valid moves, invalid moves, and game outcomes

## Technical Skills Demonstrated
- SQL stored procedures
- Database design and manipulation
- Local and session variables
- Conditional logic (IF, ELSEIF, CASE)
- Subqueries and NULL handling
- Custom exception handling (SIGNAL SQLSTATE)
- Testing and debugging

## How to Play
1. Execute the SQL script in a MySQL environment.
2. Use the `player_move` procedure to make a move by specifying the player, row, and column.

   ```sql
   CALL player_move('X', 1, 1);
   CALL player_move('O', 2, 2);
   ```

3. Alternate turns until a winner or tie is declared.
4. Reset the board to start a new game.

   ```sql
   CALL reset_tic_tac_toe();
   ```

## Planned Enhancements
- Refine game-ending logic and edge-case handling
- Strengthen database constraints and input validation
- Separate game implementation from test cases
- Include screenshots demonstrating gameplay
