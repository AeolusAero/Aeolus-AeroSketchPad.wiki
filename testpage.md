


<br>

## Discretization Panel

![image](https://github.com/joseijedema/testing/assets/159431848/ff5b1d46-a72b-4bd7-9fe4-cee0f35abacd)

|||
|---|---|
|**Smooth surface**|When enabled, the interpolation between the sections is based on splines instead of a piece-wise linear approach. This usually provides more smooth surfaces. In any case, the lofted wing will exactly match the sections provided in the Geometry panel.|
|**Number of panels per strip**|Controls the mesh density in the chord-wise direction. A value of 48 is recommended in general. Higher values typically increase fidelity but also computational cost.|
|**Mean panel aspect ratio**|Controls the mesh density in the span-wise direction. The panel aspect ratio is the ratio of length (chord-wise) to width (span-wise). Typically, the flow property gradients in the chord-wise direction are much higher than in the span-wise direction. For typical wings, it is therefore recommended to set this parameter to 0.3. Higher values typically increase fidelity but also computational cost.|
|**Panel distribution**|Controls the span-wise panel refinement on the selected strip. “Outboard” produces a denser mesh at the tip of the strip. “Inboard” produces a denser mesh at the root of the strip. “Both” produces a denser mesh at the root and the tip of the strip.|


<br>

## Airfoil Discretization Panel

![image](https://github.com/joseijedema/testing/assets/159431848/3247c269-413e-4140-adcf-8fa4a5e8cf3e)


|||
|---|---|
|**Airfoil Selection|You can change the section’s airfoil using the drop-down list. This list contains all airfoils available in your airfoil catalogue.|
|**Panel concentration at leading and trailing edge**|Each airfoil is defined by an arbitrary number of points in normalized coordinates (,). These can be inspected in the Airfoil discretization view (Figure 13, blue points). Aeolus ASP does interpolate between these points to introduce additional points which provide for the discretization with panels. As a rule of thumb, the panel density should be high in areas of large pressure gradients dcp/d and vice-versa. Typically, the pressure gradient is high near the leading edge (LE) and trailing edge (TE), and low in the center. Therefore, the panel vertices (black) are compacted at the leading and trailing edge by moving them along the airfoil contour from a virtual source, by default located at 60% chord. This discretization is recommended for typical cases. However, you can control the intensity and the location of the virtual source on the top and bottom surface of the airfoil by means of the sliders and inspect the result (black points) in the 2D chart.|
||![image](https://github.com/joseijedema/testing/assets/159431848/6d4666e9-7e0a-47f3-87df-911ac3f49f78)|
|**Normalized Airfoil Coordinates**|The table below provides a review of the coordinates of the original points (blue) and the panel vertices (black).|
