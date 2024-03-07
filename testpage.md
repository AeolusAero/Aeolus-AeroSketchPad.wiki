<br>## Geometry Panel

![image](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/7cf2ebe6-c738-4ff6-8a64-71e59fe42646)

_Position_

|||
|-------|--|
|Origin|Location of the wing’s local coordinate system with respect to the global coordinate system|
|Reference chord|Controls the location of the wing root with respect to the local coordinate system and the reference line as shown in this picture (the definition of the global coordinate system):<br>![image](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/44e342c2-a731-49b6-8629-cf499fb47dec)<br>`𝛼∞` angle of attack<br>`𝛼𝑤𝑡1` wing twist angle of the 1st section<br>`𝜖𝑟𝑒𝑓` chord-wise origin<br>`𝑙1` chord of the 1st section<br>`𝑉∞` freestream velocity<br>`x,y,z` wing’s local coordinate system|



<br>_Characteristic parameters_

For information only, shows the most important parameters of the wing.




<br>_Settings_

Different chord length definitions exist in the literature. Therefore, the user may choose between the two definitions shown in the figure below:<br>![image](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/01bde4ed-26fd-4b14-998d-0f87c3c623b7)




<br>_Wing sections_

> Discrete Sections define the wing shape. A linear interpolation between two neighboring sections creates the wing surface as indicated in the figure below.

![image](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/fa017131-ccb3-4d7f-aabe-c241092b46b3)

Each line in the table corresponds to a section. A section is constructed from the following parameters: 

Parameter &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Explained
-------|-------------------
Airfoil name | Assigns an airfoil from the airfoil-catalogue to a section. The drop-down list also contains airfoils from imports. For additional settings, click on the respective node in the Model Tree’s branch Airfoils to review the airfoil shape and or refine the panel distribution if necessary.
spanwise position `s-Pos` | Is the span-wise position of a section. The distance is measured from the global origin and along the so-called Reference Line
Chord length `𝒍` | Is the nominal chord length of an airfoil. The final chord length of a section also depends on the sweep angle|
Twist angle `𝜶𝒘𝒕` | Rotates an airfoil around the y-axis. In degrees.
Sweep angle `𝝓` | Rotates an airfoil and the reference line around the –z -axis. That is, positive values yield a swept-back wing. The sweep angle of a section 𝑖 applies to the wing portion between section 𝑖 and 𝑖+1. That is, each wing segment may have a different sweep angle. No sweep angle is required for the last section. Unit: degree
Dihedral angle `𝜹` | Rotates an airfoil and the reference line around the –x –axis. This parameter is similar to the sweep angle as each portion of a wing between two sections may have a different sweep angle. As shown in Figure 10, this feature also enables modelling of winglets or highly non-planar configurations including C-wings, and Boxwings. In degrees.<br>![image](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/5014d2ad-530e-498b-b56f-a7fe992a99da)<br>
Insert new/ Remove | You may add or remove sections by clicking `insert new` (adds a new section after this one), or `remove` (removes this section). The minimum number of sections is 2. There is no limitation on the maximum number.





<br>## Discretization Panel

![image](https://github.com/joseijedema/testing/assets/159431848/ff5b1d46-a72b-4bd7-9fe4-cee0f35abacd)

|||
|---|---|
|**Smooth surface**|When enabled, the interpolation between the sections is based on splines instead of a piece-wise linear approach. This usually provides more smooth surfaces. In any case, the lofted wing will exactly match the sections provided in the Geometry panel.|
|**Number of panels per strip**|Controls the mesh density in the chord-wise direction. A value of 48 is recommended in general. Higher values typically increase fidelity but also computational cost.|
|**Mean panel aspect ratio**|Controls the mesh density in the span-wise direction. The panel aspect ratio is the ratio of length (chord-wise) to width (span-wise). Typically, the flow property gradients in the chord-wise direction are much higher than in the span-wise direction. For typical wings, it is therefore recommended to set this parameter to 0.3. Higher values typically increase fidelity but also computational cost.|
|**Panel distribution**|Controls the span-wise panel refinement on the selected strip. “Outboard” produces a denser mesh at the tip of the strip. “Inboard” produces a denser mesh at the root of the strip. “Both” produces a denser mesh at the root and the tip of the strip.|


<br>## Airfoil Discretization Panel

![image](https://github.com/joseijedema/testing/assets/159431848/3247c269-413e-4140-adcf-8fa4a5e8cf3e)


|||
|---|---|
|**Airfoil Selection|You can change the section’s airfoil using the drop-down list. This list contains all airfoils available in your airfoil catalogue.|
|**Panel concentration at leading and trailing edge**|Each airfoil is defined by an arbitrary number of points in normalized coordinates (,). These can be inspected in the Airfoil discretization view (Figure 13, blue points). Aeolus ASP does interpolate between these points to introduce additional points which provide for the discretization with panels. As a rule of thumb, the panel density should be high in areas of large pressure gradients dcp/d and vice-versa. Typically, the pressure gradient is high near the leading edge (LE) and trailing edge (TE), and low in the center. Therefore, the panel vertices (black) are compacted at the leading and trailing edge by moving them along the airfoil contour from a virtual source, by default located at 60% chord. This discretization is recommended for typical cases. However, you can control the intensity and the location of the virtual source on the top and bottom surface of the airfoil by means of the sliders and inspect the result (black points) in the 2D chart.|
||![image](https://github.com/joseijedema/testing/assets/159431848/6d4666e9-7e0a-47f3-87df-911ac3f49f78)|
|**Normalized Airfoil Coordinates**|The table below provides a review of the coordinates of the original points (blue) and the panel vertices (black).|
