* TechDraw is now using the FreeCAD 0.17 codebase.
* Commit 572e222e changed the names of some properties in DrawViewDimension and Measurement.  Drawings from before this commit will not load correctly unless the property names are edited in the FCSTD file.  Affected properties are:
   * Dimension.ProjectionType -> Dimension.MeasureType
   * Dimension.References -> Dimension.References2D
   * Measurement.References -> Measurement.References3D
   * NEW Dimensions.References3D    
