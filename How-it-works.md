Rundown:
* script creates the canvas and creates a ChessView object.
* ChessView objects have a ChessModel attribute called gamestate.
* ChessView just displays the board based on the gamestate.
* Gamestate stores a 2D array; empty squares hold None and occupied squares hold the current piece object.
* Each chess piece class has a valid_placements method that returns a list of coordinate tuples that are valid destinations for that piece given the current state of the board.