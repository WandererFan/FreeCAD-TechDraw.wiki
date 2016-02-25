To build a TechDraw-enabled FreeCAD, follow the instructions for your platform (Windows Linux Mac) from the FreeCAD wiki, except clone this repository's TechDraw branch rather than the main FreeCAD repository's master branch. To accomplish the last part, replace the git clone https://github.com/FreeCAD/FreeCAD.git free-cad-code with:

git clone https://github.com/WandererFan/FreeCAD-TechDraw.git free-cad-code
cd free-cad-code
git checkout TechDraw
 