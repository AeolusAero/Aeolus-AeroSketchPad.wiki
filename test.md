## Set weight, altitude, and speed

**_Click on `Flight Condition` to set weight, altitude, and speed_**

In this example, let us analyze cruise flight aerodynamics. The aircraft weight shall be 27 468N (2800 kg), altitude 3000m (density altitude) and true airspeed (TAS) 80m/s.

When you have entered the values as shown below, the diagram shows the flight condition being in the light-grey area. This area marks all acceptable flight conditions, whereas the red and dark-grey areas raise warnings.

![image](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/a2ba1f8d-1e71-4954-9a34-b0e8f5d3b0f2)

Note, that during the entire modelling process, Aeolus ASP is continuously checking for warnings. The ![image](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/d5a12bf6-49bd-47cf-a571-0d728d7723e5) sign indicates that the current model has at least one warning. This is normal to occur when you are in the modelling process. However, when your model is finished you can use this feature to make sure that there are no warnings before launching the analysis. Warning signs in the _Model Tree_ show you where they occur, and the warning signs in the _Property Panel_ provide useful tooltips when scrolling over them. Also, more details on all warnings can be found by clicking on the `Check node` in the _Model Tree_.

The definition of the flight condition is complete. Note, that the angle of attack will be part of the solution. That is, Aeolus ASP will search for the angle of attack at which the entire aircraft configuration (here only 1 wing) provides the required lift.

To keep this tutorial simple, we will skip modelling the stabilizers as well as the remaining nodes “_Computation_” and “_Check_”. Let’s jump to the analysis and the results first.

## Run the analysis

The modelling is complete, and you can launch the analysis. Click the ![button2-aeolusasp](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/4bb49f5b-e83a-4d29-b731-3084d4fba220) button in the toolbar:

![image](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/0ba13a3d-dd04-48ca-8fb1-7ac13fe0ad54)

The computation starts using 4 CPU cores by default. After a few seconds you will see the pressure distribution plot in the _Canvas Panel_. The _Tree Panel_ has switched to the _Results Tree_, which now contains several items providing access to the different results.

![image](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/80835782-c020-47ca-ace5-36fd3a84a480)

Feel free to inspect the results by navigating through the Results Tree. For example, the pictures below show how to access
* the aerodynamic loads
* the aircraft’s efficiency at different speeds and altitudes
* the local pressure distribution over a section

![image](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/3d0dae58-cf6f-4e78-a78a-a7812c4c2c5f)

![image](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/8ba3198d-87d3-4129-b5ad-76f90e3c33e7)

![image](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/eb42fef3-07b8-4d43-bd46-825f1b466e1f)



