# PRODIGY_SD_04
A Sudoku solver that solves puzzles automatically. The program takes an input grid from the user representing an unsolved Sudoku puzzle and uses an algorithm to fill in the missing numbers.
 Algorithm:

1. **Backtracking Algorithm:**

   * For each empty cell in the grid:

     * Try placing each number from 1 to 9.
     * Check if the number is valid by ensuring it doesn't violate the Sudoku rules (i.e., no duplicates in the row, column, or 3x3 subgrid).
     * If valid, move to the next empty cell recursively.
     * If a conflict occurs, backtrack and try the next number.
     * If the entire grid is filled correctly, the Sudoku is solved.
2. **Steps in the Algorithm:**

   * Find an empty cell in the Sudoku grid.
   * For each number from 1 to 9:

     * Check if placing the number in the current cell is valid.
     * If valid, recursively attempt to solve the next cell.
     * If the grid is filled successfully, return true (solved).
     * If any conflict occurs during recursion, reset the cell and try the next number.
   * If no valid number can be placed, backtrack to the previous step.

---
 Skills Used:

* **Backtracking**: A trial-and-error approach for solving constraint satisfaction problems.
* **Recursion**: To explore possible solutions step-by-step and backtrack when necessary.
* **Array Manipulation**: To store and check the Sudoku grid and rules.
* **Condition Checking**: To verify the validity of a number in the current row, column, and 3x3 subgrid.

---

 Time Complexity:

* **Worst Case**: $O(9^{n^2})$ where $n$ is the size of the grid (typically $n = 9$ for a standard 9x9 Sudoku). This is due to the backtracking approach where the algorithm attempts placing each of 9 possible values in each cell.
* **Best Case**: $O(n^2)$, when the grid is already filled, requiring only validation.
