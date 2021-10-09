To help with debugging there are debugger visualizers or debugging helpers allowing to display a variable in a manner appropriate to its data type. For Visual Studio there is also an extension displaying graphical representations of geometries during debugging.

### Visual Studio

For Visual Studio 2013, 2015, 2017, 2019 debugger visualizers are installed together with the Graphical Debugging extension available [here](https://marketplace.visualstudio.com/items?itemName=AdamWulkiewicz.GraphicalDebugging)

![Graphical Debugging for Visual Studio](https://raw.githubusercontent.com/awulkiew/graphical-debugging/master/Visual_Studio_2017/GraphicalDebugging/preview.png)

For Visual Studio 2012, 2013, 2015, 2017, 2019 you may also manually use **\*.natvis** files from [here](https://github.com/awulkiew/graphical-debugging/tree/master/Visual_Studio_2017/GraphicalDebugging), in particular [this file](https://github.com/awulkiew/graphical-debugging/blob/master/Visual_Studio_2017/GraphicalDebugging/BoostGeometry.natvis)

### QtCreator

For QtCreator you may use files from [here](https://github.com/awulkiew/debugging-helpers), in particular [this file](https://github.com/awulkiew/debugging-helpers/blob/master/QtCreator4/boost-geometry.py)