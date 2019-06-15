This is the preliminary draft of the documentation for the first version of Inferno, the dynamic software package for the cellular-automata simulation of land wildfires.

**Documentation**

---

`inferno.CreateRandomGrid(width, length, tree_density, starting_coordinate_width, starting_coordinate_length)`

Creates a forest fire grid on which a fixed number of trees are placed completely randomly. The `width` and `length` selectors allow for input of the width and length of the rectangular grid, measured in number of grid squares. The `tree_density` keyword is a number corresponding to the number of trees that should be placed randomly on the grid. The `starting_coordinate_width` and the `starting_coordinate_length` selector are used to specify the bottom-left coordinate of the grid (see `inferno.CompositeGrid` function).

This function returns a list of elements in the form: `[[x-coordinate, y-coordinate], tree]`. The `x-coordinate` and `y-coordinate` values represent the coordinates of a tree, the `tree` value takes on the value of either 0 or 1, representing whether the grid square contains a tree or not.

---

`inferno.CreateFixedGrid(width, length, coordinate_file, starting_coordinate_width, starting_coordinate_length)`

Creates a forest fire grid on which trees are placed based on data from a file inputted by the user. The coordinate file a plain text file of 2-dimension lists of the form: `[x-coordinate, y-coordinate]`, separated by commas, representing placements of trees. The other input variables and the output is the same as `inferno.CreateRandomGrid`.

---

`inferno.spread_random_fire(grid_found)`

The "burn" value also takes on a value of either 0 or 1, and signifies whether a grid square has burned (if the grid square contains a tree, meaning "tree = 1"). The "iterations value represents