Generated using the Java version 
(image sizes reduced for web viewing, the AR framework can create higher resolution images than these).


US Census
---------
Using the datsaset for the [Racial Dot Map](http://www.coopercenter.org/demographics/Racial-Dot-Map)
 (thank you to Dustin Cable for sharing), the following images represent the
 population of the US as captured in the 2010 census.
 
 High-definition alpha composition with racial distribution information.

 ![]([https://raw.github.com/JosephCottam/AbstractRendering/wiki/images/DotPopulationRaces.png)


 Perceptually corrected, high-definition alpha composition of raw populations.
 
 The full data range is guaranteed to be visible and color interpolation is done
   on cube-root transformed values to do approxiate perceptual correction.
 
 ![]([https://raw.github.com/JosephCottam/AbstractRendering/wiki/images/DotPopulationHDExp.png)

 Simulating standard alpha composition.

 Approximation of what would occur if no Abstract Rendering specific techniques were employed.

 ![]([https://raw.github.com/JosephCottam/AbstractRendering/wiki/images/DotPopulationMinalpha.png)

 Clipwarn analysis uses Abstract Rendering to determine where over saturation (black)
 and under saturation (gray) were present in the standard alpha composition version.

 ![]([https://raw.github.com/JosephCottam/AbstractRendering/wiki/images/DotPopulationRaces.png)
 




