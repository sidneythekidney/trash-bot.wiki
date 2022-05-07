# How it Works

This page provides a brief introduction to how the chess engine works and the logic behind it

## Efficient Move Generation
Since most chess engines find best moves by evaluating all possible positions up to a certain depth (disregarding the use of optimizations such as alpha-beta pruning), efficient move generation and storage of board state is critical to the success of all chess engines.

At first glance, it may seem reasonable to just search through all possible games and return the move that is guaranteed to lead to checkmate. However, the number of moves increases exponentially, making this unfeasible. For example, the number of possible games at a mere depth of 6 from the opening position is 119,060,324. The number of total possible games was estimated by legendary mathematician Claude Shannon to be 10^120. To put this into perspective, a liberal estimate of the number of atoms in the universe is 10^82. Clearly, chess is an extremely complicated game, and may very well never be solved. With so many possible games, the efficiency of the engine makes a massive difference in its performance.

To store piece position efficiently and provide quick move calculation, pieces were stored in 12 different bitboards with each bitboard representing the positions of a different type of piece. Since there are 64 squares on a chess board, each bitboard needs 64 bits and was represented using an unsigned 64-bit integer. For example, the white pawn bitboard for the opening position can be seen below

![image](https://user-images.githubusercontent.com/53071155/167239854-833ebba1-2a2a-4c2d-9a0a-cdab470ab040.png)
