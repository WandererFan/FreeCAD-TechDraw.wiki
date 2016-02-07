
The TechDraw Python API is not consistent with the Drawing API.  For details, see:  
[Python API](Python-scripting)    
[Macro Conversion](MacroConversion)  

Draft module addDraftView function does not work with TechDraw.  The TechDraw::DrawViewDraft object provides some of this functionality. New Draft/Arch functions to provide full functionality are planned. 

A partial solution to converting Drawing module pages to TechDraw pages is provided by [moveViews.py](https://github.com/WandererFan/FCDraw2Test/blob/master/Scripts/moveViews.py).

Some Drawing templates use SVG constructs that TechDraw can not handle yet.  This is primarily related to the use of "transform=translate" clauses to determine the position of editable fields on the sheet. 