## Set weight, altitude, and speed

**Click on `Flight Condition` to set weight, altitude, and speed**

> In this example, let us analyze cruise flight aerodynamics. The aircraft weight shall be 27 468N (2800 kg), altitude 3000m (density altitude) and true airspeed (TAS) 80m/s. When you have entered the values as shown below, the diagram shows the flight condition being in the light-grey area. This area marks all acceptable flight conditions, whereas the red and dark-grey areas raise warnings.

![image](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/a2ba1f8d-1e71-4954-9a34-b0e8f5d3b0f2)

> [!NOTE]
> During the entire modelling process, Aeolus ASP is continuously checking for warnings. The warning-sign ![warning-sign-aeolus](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/e080b23b-54e3-4843-bf57-820b174372c3) indicates that the current model has _at least_ one warning. This is normal to occur when you are in the modelling process. However, when your model is finished you can use this feature to make sure that there are no warnings before launching the analysis. Warning signs in the _Model Tree_ show you where they occur, and the warning signs in the _Property Panel_ provide useful tooltips when scrolling over them. Also, more details on all warnings can be found by clicking on the `Check node` in the _Model Tree_.

The definition of the flight condition is complete. Note, that the angle of attack will be part of the solution. That is, Aeolus ASP will search for the angle of attack at which the entire aircraft configuration (here only 1 wing) provides the required lift. To keep this tutorial simple, we will skip modelling the stabilizers as well as the remaining nodes “_Computation_” and “_Check_”. 

Let’s jump to the analysis and the results first.