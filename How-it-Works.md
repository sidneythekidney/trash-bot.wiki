# How it Works

This page provides a brief introduction to how the chess engine works and the logic behind it

## Efficient Move Generation
Since most chess engines find best moves by evaluating all possible positions up to a certain depth (disregarding the use of optimizations such as alpha-beta pruning), efficient move generation and storage of board state is critical to the success of all chess engines.