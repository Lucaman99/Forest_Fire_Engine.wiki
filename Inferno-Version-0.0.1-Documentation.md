This is the preliminary draft of the documentation for the first version of Inferno, the dynamic software package for the cellular-automata simulation of land wildfires.

**Documentation**

`inferno.CreateRandomGrid(width, length, tree_density, starting_coordinate_width, starting_coordinate_length)`

Creates a forest fire grid on which a fixed number of trees are placed completely randomly. The "width" and "length" selectors allow for input of the width and length of the rectangular grid, measured in number of grid squares. The "tree_density" keyword is a number corresponding to the number of trees that should be placed randomly on the grid. The "starting_coordinate_width" and the "starting_coordinate_length" selector are used to specify the bottom-left coordinate of the grid (see CompositeGrid function).

