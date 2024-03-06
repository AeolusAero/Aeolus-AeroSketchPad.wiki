

## CL(AOA), CD(AOA), CM(AOA)

This panel shows the coefficients at the tested and the final angle of attack, tabulated and in the 2D plot. The first 3 AOAs are the test AOAs, which are used internally by the solver to find the final AOA.

![image](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/cad62412-4cfc-445c-8076-c991220b11fe)

<sup>_CL(AOA) PANEL AND CHART_</sup>




## Lift-to-Drag Panel

The Lift-to-Drag Panel and Chart shows the lift-to-drag for different combinations of altitude and true airspeed, based on the computed 𝐶𝑑(𝐶𝑙) approximation. This approximation is based on the four AOAs and is shown in the property panel. The chart provides a great overview of the lift-to-drag at different flight conditions in terms of altitude and speed. The yellow dot highlights the current flight condition.

![image](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/37e835b8-7a1d-4f0a-870d-9daad2b15a7f)



## CDI(CL), CD(CL) Panel and Chart

The CDI(CL), CD(CL) Panel and Chart shows the drag curve of the aircraft based on a quadratic approximation using the 4 AOAs. The tangent shows the condition for the max lift-to-drag ratio of the current model.

![image](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/aa980d41-7649-42f2-96e4-a7c349a4d768)



## Required Thrust / Power Chart 

These nodes show the required thrust and required power of the current model as a function of true airspeed. The yellow dot highlights the current flight condition.

![image](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/eeb0f376-8e98-430e-b081-a8efcccee683)



## Wing-specific Results

So far, all results refer to the aircraft level. That is, including all wings and propulsion at once. For a more fine-grained inspection of results, each wing in the model provides its own results under a separate tree node. Many of these nodes reuse the same format of the results discussed above. However, the wing-specific results are described below.

### Wing Summary

This panel provides tabulated data of the major results at the final AOA for the specific wing, including
|Tab|Data|
|---|---|
|Aerodynamic loads|Force vector<br>Moment vector<br>Lift<br>Drag<br>Coefficients 𝐶𝑙 𝐶𝑑𝑖 𝐶𝑑 𝐶𝑚<br>Coefficient references 𝑆𝑟𝑒𝑓,𝐶𝑟𝑒𝑓|
|Flight physics|Aerodynamic center<br>Center of pressure|
|Efficiency|Oswald factor<br>Lift/Drag in the current flight condition<br>Max possible Lift/Drag of the configuration|
|Structure|Wing root bending moment|


### Pressure Distribution 3D/2D Panel and Chart

![image](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/12054c8d-843f-4186-84b7-4200e6bb5089)

Use the slider in the Property Panel to sweep through the wing’s strips and inspect the chord-wise pressure distribution in the 2D chart. Tabulated 𝐶𝑝 data can be found in the property panel using the Pressure distribution 3D node.

### CL(Y), CD(Y), CM(Y)

Tabulated and plotted data of the wing’s local strip-wise coefficients are shown across the span. Note, that all local coefficients refer to the wetted area. Using the wetted area instead of the projected area is much more robust and suitable for complex, non-planar configurations. One example would be a boxwing, where the projected area of the vertical parts of the wing goes to zero, which yields very large coefficients without physical meaning. Therefore, local coefficients are referring to the wetted area. This is denoted by the subscript _“wet”_.

![image](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/e41891e3-3683-468e-8f65-5f66a88b2e49)

<sup>_CL(Y) PANEL AND CHART_</sup>

### CL(AOA), CD(AOA), CM(AOA)

### Lift Distribution

The Lift Distribution Panel and Chart shows the wing’s lift distribution across the span. The black line interpolates the stepwise result from the solver, which assumes a constant lift across the span of each strip.

![image](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/0710642d-c919-47f8-ac20-35d46a30ba23)


### Lift-to-Drag

Similar to ... 

### CDI(CL), CD(CL)
Similar to Cdi(Cl), Cd(Cl)

