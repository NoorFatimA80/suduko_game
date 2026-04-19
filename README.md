1. Start of the code
The program imports sys and copy.
copy is used to save and restore domains during backtracking so original data is not lost.

2. SudokuCSP Class
When this class is created, it prepares the whole Sudoku problem.
Variables
All 81 cells are stored as (row, column) pairs.
Domains
Each cell gets possible values:
If the cell already has a number, its domain contains only that number
If the cell is empty (0), its domain contains numbers from 1 to 9
Neighbors
For every cell, neighbors are defined:
All cells in the same row
All cells in the same column
All cells in the same 3×3 box
This ensures that constraints of Sudoku are followed.
Counters
Two counters are used:
backtrack_calls counts how many times backtracking runs
backtrack_failures counts how many times it fails

4. revise function
This function checks two variables.
It removes values from the first variable if they conflict with the second variable.
If any value is removed, it returns True.
This helps in reducing invalid options.

4. ac3 function
This function applies arc consistency.
It creates a queue of variable pairs and processes them one by one.
For each pair, it calls the revise function.
If any variable loses all its values, the function returns False.
Otherwise, it continues until the queue is empty.
This step reduces domains before search begins.

5. select_unassigned_variable
This function selects a variable that is not yet assigned.
It chooses the one with the smallest domain.
This helps reduce the number of possibilities and speeds up solving.

7. forward_check function
When a value is assigned to a variable:
The domain of that variable is reduced to that single value
AC3 is applied to its neighbors
This removes invalid values early.

7. backtrack function
This is the main solving part.
Steps followed:
Increase the call counter
If all 81 cells are assigned, the solution is complete
Select an unassigned variable
Try all values in its domain
For each value:
Apply forward checking
If it works, continue recursively
If it fails, undo the assignment
If no value works, increase the failure counter and return failure.

9. solve_sudoku function
This function manages the whole process.
Reads the Sudoku puzzle from a file
Creates the CSP object
Runs AC3 first
Assigns already fixed values
Starts backtracking
At the end, it builds and returns the solution grid along with statistics.

9. Main execution
The program runs the solver on four files:
easy.txt, medium.txt, hard.txt, and veryhard.txt
For each file:
It prints the solved Sudoku
It prints the number of calls and failures
If a file is missing, it prints an error message.

11. Overall working
The program first reads the puzzle, then reduces possible values using AC3.
After that, it uses backtracking with forward checking to find the correct solution.
Finally, it prints the solved Sudoku.
Final idea
AC3 reduces unnecessary values at the beginning.
Backtracking tries different possibilities to reach a solution.
Forward checking avoids wrong choices early.
Together, these methods solve the Sudoku efficiently.
