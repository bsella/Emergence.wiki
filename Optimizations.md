For a given output, the color of each pixel is calculated using the `eval` function in each node from right to left. This could be quite expensive in terms of computation. This is why optimizing the rendering process can be extremely useful.

At first, `eval` was a pure virtual function implemented in each Node subclass, defining the node's behavior. This naive method was not the most efficient for two main reasons :
1) Constant nodes causing unnecessary function calls
2) Nodes could call the `eval` function several times, returning the same value for one pixel

**Emergence has had 3 main optimizations:**

**[[opti1](https://github.com/elirovi/Emergence/commit/86aaaba211d62a636f91fe35bf1833b2eb006147)]** Each node has a cache memory that is updated every time it's invalid. The cache is invalidated recursively by the X and Y gates on each iteration.
This method could only reduce the rendering time for graphs composed of mostly constant nodes, otherwise the rendering time could even be increased in some cases.
A pure virtual kernel was added later for each node defining only it's behavior to reduce code redundancy.

**[[opti2](https://github.com/elirovi/Emergence/commit/dc7a71c395ef6c7d865f56af4c0b5d592cb1b0f4)]** Node can be constant. Constant nodes return there cache memory directly instead of recalculating it's value. Node having only constant parameters are constant. The first optimization is undone.

**[[opti3](https://github.com/elirovi/Emergence/commit/2975822595abcec60741160d3c39dd56c01bfc89)]** Each pixel has an id. The value of each node is evaluated one time per pixel according to it's id.