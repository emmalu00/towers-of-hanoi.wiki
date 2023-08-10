This project was created in Visual Studio using Windows Forms. 

![image](https://github.com/emmalu00/towers-of-hanoi/assets/106994328/816cf7da-d9da-4663-be95-0c6c2efaa076)


The GUI is structured with:
* A Button and a **NumericUpDown** control in the top left hand corner that allows the user to change the number of discs and start a new game. The default number of discs is 3, but the user may choose to play a game with up to 11 discs. 
* A label in the top center that help keep track of the number of moves made. 
* A Button and a NumericUpDown control with a corresponding Label in the top right hand
corner. The button triggers the program algorithm to solve the puzzle automatically. The
NumericUpDown control changes the delay between steps in milliseconds. 
* In the middle, there are three FlowLayoutPanels. These columns represent the poles/pegs for the discs to slide onto. The discs are created dynamically.
* The Buttons below the FlowLayoutPanels allow the user to move discs between each of the panels. Note that Move Left in the first panel allows discs to be moved from panel one to panel three and Move Right on the third panel allows discs to be moved from panel three to panel one.

