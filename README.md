# Sudoku-Generator
# AP CSA: Sudoku Generator
By: Ishan K.
Description: This is a Java console application that algorithmically generates and prints a completely solved 9x9 Sudoku puzzle adhering to standard Sudoku rules.

## How to Run the Program
1. Download the `SudokuGenerator.java` file.
2. Open your terminal or command prompt and navigate to the folder where the file is saved.
3. Compile the program using: `javac SudokuGenerator.java`
4. Run the program using: `java SudokuGenerator`

How it generates a Board:
The program generates a andomized 9x9 Sudoku board by first initializing a 1D array with values 1 through 9 and randomizing their order using the Fisher-Yates shuffle algorithm. Next, nested loops iterate through the rows and columns of the 9x9 2D array matrix. To ensure compliance with all Sudoku rule constraints without needing backtracking, a mathematical shifting formula "(c + (r * 3) + (r / 3)) % 9" that maps the shuffled 1D array elements dynamically across each row, acknolweding boundries.

## Files Included
* `SudokuGenerator.java` - Main Java source code containing the 2D array matrix logic.
* `DesignDocument.pdf` - Two-page technical design documentation.
* `README.md` - Project overview and execution instructions.
