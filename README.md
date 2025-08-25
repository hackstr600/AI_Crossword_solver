This project was completed as part of Harvard's CS50 AI with Python course.
Most of the helper code was provided, but I implemented the
constraint satisfaction logic to automatically generate crosswords.

Note: Description is AI generated, bc I'd rather spend my time coding than writing about
what I code

1. The Goal
The goal is to fill in a crossword puzzle automatically using words from a given list.
The program uses **constraint satisfaction problem (CSP)** techniques like node consistency, arc
consistency (AC-3), and backtracking search to ensure the crossword is filled correctly.
2. The Structure
There are two main files:
- **generate.py** — runs the crossword generator, enforces constraints, and solves the puzzle
- **crossword.py** — provided helper code that defines crossword variables, structure, overlaps,
etc.
Inputs:
- A *structure file* (e.g., `structure0.txt`) that defines the crossword’s grid layout (which cells are
blank/filled).
- A *words file* (e.g., `words0.txt`) that provides the list of words to use.
Optional:
- An output image file (e.g., `output.png`) to save the completed crossword as an image.
3. Implementation
### Core methods I implemented in `generate.py`:
- **enforce_node_consistency()**
Removes words from a variable’s domain if they don’t match its length.
- **revise(x, y)**
Ensures variable `x` is arc-consistent with variable `y` by removing words that don’t fit the overlap.
- **ac3()**
Runs the AC-3 algorithm to enforce arc consistency across all variables.
- **consistent(assignment)**
Checks that a partial assignment is valid:
- All words are unique
- Word lengths match
- Overlapping letters are consistent
- **order_domain_values(var, assignment)**
Implements the “least-constraining value” heuristic: orders a variable’s possible words by how few
conflicts they cause with neighbors.
- **select_unassigned_variable(assignment)**
Chooses the next variable to assign using heuristics:
- Minimum Remaining Values (MRV)
- Degree heuristic (most neighbors)
- **backtrack(assignment)**
Uses recursive backtracking search to assign words until the crossword is solved.
4. Result
When you run the program, it will:
1. Read the crossword structure and word list
2. Apply CSP techniques to solve the puzzle
3. Print the crossword in the terminal
4. Optionally, save it as an image file