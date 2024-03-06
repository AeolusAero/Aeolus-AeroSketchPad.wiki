## Defining the wing shape 

* **Click on `Geometry` in the _Model Tree**

![image](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/74bec090-cbf6-4894-83b7-e7b2e9b536ea)

The _Property Panel_ shows the current geometry parameters of the default wing (which we need to change in the following). 

The bottom table contains three lines. These are the sections defining the current wing. Again, you can add or remove sections here. Select any line in the table to highlight the section in the 3D view in the _Canvas Panel_. 

![image](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/86d683f9-96cc-4c50-a616-76786afd6998)

<sup>_Property Panel_</sup>

The columns contain the parameters of each section: Airfoil, span-wise position, chord length, twist angle , sweep angle , and dihedral .

![aeolus-defining-wing-shape](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/2370fbf5-90a4-4038-a3be-4d694f106995)





The wing which we want to model in this example consists of 4 sections and is swept forward:

![image](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/f2237b4a-835a-4c05-9059-776b116672b4)


* **Here, the sweep angle shall refer to the leading edge. Therefore, set the `reference chord` to `0%`.**

* **Add a 4th section to the table by clicking on any `insert new` button.**

* **All sections shall have the NLF(1)-0115 airfoil. Use the drop-down menu to change all airfoils from NACA63612 to NLF(1)-0115.**

* **Finally, apply the dimensions in the table columns as shown below:**

![image](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/cef08959-41ad-4a91-a71b-c31383c4fa25)

We have now fully defined the wing shape.  

> [!TIP]
> More information on wing geometry definition can be found in the Reference Manual. **_(ADD LINK!)_**

Note, that due to symmetry only the right semi-span needs to be modelled. 

* **Click on ![image](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/a92c4bf9-dba5-411d-a04f-c3fecdd4539e) to toggle the display of the left wing.**

The ![button-aeolusasp](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/3a024ce0-e5e4-47b8-a434-95eaffa86a90) button fits the model in the 3D view. You can control the 3D view with the following mouse commands on the _Canvas Panel_:

![mouse-commands-canvas-panel-aeolusasp](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/6b033ead-3898-48b3-bccc-28c72729220a)

If you wish to inspect a certain region in more detail, you can click the ![image](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/d29e5cee-d141-41dc-bc2b-355c64b0bb96) button in the tool bar and select the new center of rotation on the 3d model. Use fit view ![button-aeolusasp](https://github.com/AeolusAero/Aeolus-AeroSketchPad/assets/159431848/8f693f78-b21f-4f63-93f6-83cf51ceef0e) to reset the center of rotation.