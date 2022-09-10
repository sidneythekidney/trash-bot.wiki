# Getting Started

This page provides a guide to installing and running the chess engine locally

To install and run the engine locally follow the simple instructions below
1. From the command line run ```$ git clone https://github.com/sidneythekidney/trash-bot.git```
2. Run ```$ cd trash-bot```
3. For a UCI chess executable for Linux, run ```$ make trash_bot_linux```
4. For a UCI chess executable for Windows x64, run ```$ make trash_bot_windows```
5. To play the game in the terminal, set up the opening table through the following steps
6. Ensure [Python](https://www.python.org/downloads/) is installed
7. Download a .pgn.bz2 file from [Lichess open database](https://database.lichess.org/). NOTE: Smaller files will take less time to process
8. Run ```$ cd scripts``` from the main directory
9. Run the following command to extract openings from the .pgn.bz2 Lichess database file: ```$ bzcat <path to Lichess database file downloaded in step 7> | python3 extract_opening.py```. This may require bzcat to be installed using pip
10. In the scripts directory, run ```$ make convert_openings```, then ```$ ./convert_openings``` to convert openings into machine readable openings
11. Run ```$ cd ..``` to navigate back to main directory
12. Run ```$ make game```, then ```$ ./game.exe``` following along with the prompts to play with the engine.