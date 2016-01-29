Python API
===
The Python API is eventually intended to provide the full level of control afforded by the FreeCAD GUI.  This wiki page is a place to put notes currently, but will hopefully evolve towards a proper API description.

Python interface to the TechDraw workbench:
---
TBD

Python interface to the existing Drawing workbench:
---
    In App/AppDrawingPy.cpp:

    project("O!|O!")
      [visiblyG0,visiblyG1,hiddenG0,hiddenG1] = project(TopoShape[,App.Vector Direction, string type])
      -- Project a shape and return the visible/invisible parts of it.
    
    projectEx("O!|O!")
      [V,V1,VN,VO,VI,H,H1,HN,HO,HI] = projectEx(TopoShape[,App.Vector Direction, string type])
      -- Project a shape and return the all parts of it.
    
    projectToSVG("O!|O!sff")
      string = projectToSVG(TopoShape[,App.Vector Direction, string type])
      -- Project a shape and return the SVG representation as string.
    
    projectToDXF("O!|O!sff")
      string = projectToDXF(TopoShape[,App.Vector Direction, string type])
      -- Project a shape and return the DXF representation as string.

    removeSvgTags("s")
      string = removeSvgTags(string) -- Removes the opening and closing svg tags
      and other metatags from a svg code, making it embeddable
    
    In Gui/AppDrawingGuiPy.cpp:
    
    open("et")
      No docs
    insert("et|s")
      No docs
    export("Oet")
      No docs