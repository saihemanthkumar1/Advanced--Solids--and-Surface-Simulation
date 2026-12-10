### Experiment 9: Static Structural Simulation of a Simply Supported Beam

**Aim:**

To perform a linear static structural finite element analysis of a simply supported beam modeled from AISI 4340 alloy steel under a uniformly distributed load of 200 N using 3DEXPERIENCE SIMULIA, and to evaluate the resulting deflection behavior and displacement contour distribution across the beam span.

**Procedure:**

1. Open the 3D beam geometry in 3DEXPERIENCE CATIA and switch to the structural simulation environment to set up a static structural analysis scenario.
2. Assign AISI 4340 steel material properties to the beam part so that realistic elastic modulus, density, and Poisson's ratio values are used during computation.
3. Generate the finite element mesh on the beam model and verify that mesh density and element quality are suitable for capturing bending deformation accurately.
4. Define simply supported boundary conditions near both ends of the beam so vertical translation is restrained at the supports while allowing smooth rotational and longitudinal movement consistent with simple beam support behavior.
5. Apply a uniformly distributed load of 200 N across the top surface of the beam along the active span.
6. Solve the static analysis step and open Physics Results Explorer to inspect the deformation scale, color contour plot, and maximum displacement value.

**Outcome:**

<img width="1600" height="836" alt="image" src="https://github.com/user-attachments/assets/170dcfd8-adf1-4982-93c1-af23b616e5ef" />

**Result:**

The static structural simulation of the simply supported AISI 4340 steel beam under a 200 N uniformly distributed load was successfully solved, with the displacement contour showing zero deflection at the constrained supports and a peak deflection of 0.00337 mm near the mid-span.
