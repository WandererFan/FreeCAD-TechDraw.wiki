Welcome to the FreeCAD-TechDraw wiki!

[This](https://github.com/WandererFan/FreeCAD-TechDraw) is the development site of the [FreeCAD](http://www.freecadweb.org) Technical Drawing module (TechDraw).  TechDraw is intended as a replacement for the SVG based Drawing module.  It is based on work started by mrlukeparry.

The predecessor repositories are: 
* [ianrrees](https://github.com/ianrrees/FreeCAD_tinkering/tree/Drawing-dev)
* [mrlukeparry](https://github.com/ianrrees/FreeCAD_tinkering/tree/Drawing-dev)

[Why a new module?](whynew)  
[Development Plan](devplan)  
[Testing](testing)

[Building TechDraw](Building TechDraw)  
To build a TechDraw-enabled FreeCAD, follow the instructions for your platform ([Windows](http://freecadweb.org/wiki/index.php?title=CompileOnWindows) [Linux](http://www.freecadweb.org/wiki/index.php?title=CompileOnUnix) [Mac](http://www.freecadweb.org/wiki/index.php?title=CompileOnMac)) from the FreeCAD wiki, except clone this repository's TechDraw branch rather than the main FreeCAD repository's master branch.  To accomplish the last part, replace the `git clone https://github.com/FreeCAD/FreeCAD.git free-cad-code` with:

    git clone https://github.com/WandererFan/FreeCAD-TechDraw.git free-cad-code
    cd free-cad-code
    git checkout TechDraw

wandererfan@gmail.com