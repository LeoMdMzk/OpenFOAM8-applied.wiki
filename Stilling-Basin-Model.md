This is a 2D case of a stilling Basin. It is worth to try a 2D case before building a 3D one. The files to run this projects can be found in
[this repository](https://github.com/LeoMdMzk/OpenFOAM8-applied/tree/main/stillingBasinOutlet). Most of the files have been copied from the weirOverflow tutorial.

# Meshing
The meshing process in this case is driven by these applications:
- BlockMesh
- SurfaceFeatures
- SnappyHexMesh
- ExtrudeMesh
- CheckMesh

## BlockMesh

system/blockMeshDict defines the initial and basic mesh, where four blocks have been arranged to get an appropriate capture of the downslope and the transition to the downstream channel.
```cpp
blocks
(
    hex (10 11 1 0 15 16 6 5) (18 1 $nz) simpleGrading (0.6 1 $gdz)
    hex (11 12 2 1 16 17 7 6) (18 1 $nz) simpleGrading (1.1 1 $gdz)
    hex (12 13 3 2 17 18 8 7) (30 1 $nz) simpleGrading (1.2 1 $gdz)
    hex (13 14 4 3 18 19 9 8) (27 1 $nz) simpleGrading (1.5 1 $gdz)
);
```
## SurfaceFeatures
The object to mesh is a 3D model located in constant/triSurface/stillingBasin.stl.
In the following picture, it can be noticed that the stl file intersects the blockMesh background (a desired requisite for snnapyHexMesh).
<img src="https://github.com/LeoMdMzk/OpenFOAM8-applied/blob/main/images/StillingBasin/StillingBasin_blockMesh.png" width="700">

## SnappyHexMesh
For the refinement process the stl has been divided into three independent surfaces (in .obj format to make a clear difference from their stl parent file).

1. stillingBasin_main.obj (the main surface)
2. stillingBasin_baffle.obj (the baffle in the basin)
3. stillingBasin_end.obj (the downstream bed)

In system/SnappyHexMeshDict these surfaces are presented in the geometry dictionary.
```cpp
geometry
{
    concrete
    {
        type triSurfaceMesh;
        file "stillingBasin_main.obj";
    }
    baffle
    {
        type triSurfaceMesh;
        file "stillingBasin_baffle.obj";
    }
    bed
    {
        type triSurfaceMesh;
        file "stillingBasin_end.obj";
    }
...
}
```
As the initial blockMesh goes from a fine mesh (upstream) to a coarse mesh (downstream), a refinement box is added to capture better the flow within the basin.

```cpp
geometry
{
...
    refinementBox1
    {
        type searchableBox;
        min (40 0 0);
        max (100 1 20);
    }
}
```

<img src="https://github.com/LeoMdMzk/OpenFOAM8-applied/blob/main/images/StillingBasin/StillingBasin_refinementBox.png" width="600">

Then the refinement is done by surfaces and regions. For the regions, a distance method is used
```cpp
    refinementSurfaces
    {
    	concrete
         {
            mode distance;
            levels
            (
		(0.8 2)   // within 0.8 m of the surface -> level 2
            	(2.5 1)   // within 2.5 m of the surface -> level 2
            );
    	}
        ...
    }
```
The distance mode is a customized way of inputing different levels of refinement at different distances.

<img src="https://github.com/LeoMdMzk/OpenFOAM8-applied/blob/main/images/StillingBasin/StillingBasin_refinementRegions.png" width="400">

## ExtrudeMesh
ExtrudeMesh helps us to generate a 2D mesh from the result of snappyHexMesh (which generates a 3D mesh).

<img src="https://github.com/LeoMdMzk/OpenFOAM8-applied/blob/main/images/StillingBasin/StillingBasin_extrudeMesh1.png" width="500">

It is important to set flipNormals to yes at the end of the system/extrudeMeshDict1, so that the original $y$ coordinates of our case remain the same.
```cpp
flipNormals yes;
```

ExtrudeMesh is used again, this time to lengthen the downstream channel. See in system/extrudeMeshDict2, a slope of 0.01 is imposed
```cpp
linearDirectionCoeffs
{
    axisPt          (0 0 0);
    direction       (1 0 -0.01);
    thickness       10;
}
```
Each ExtrudeMesh file must be converted to the actual ExtrudeMeshDict when needed. The step by step process would be:

```bash
cp system/extrudeMeshDict1 system/extrudeMeshDict
extrudeMesh > extrudeMesh1.log
cp system/extrudeMeshDict2 system/extrudeMeshDict
extrudeMesh > extrudeMesh2.log
```

The overall process can be executed at once by writing on the terminal:
```bash
./Allmesh
```

Try this only when you understanded the meshing process

# Boundary conditions

The most difficult boundary condition is the outlet. Oftentimes the outlet condition downstream a stilling basin is in subcritical regime, however the zeroGradient condition is closer to a critical regime. To overcome this problem a codedMixed condition with the following reasoning.

...

# Initial conditions

## Setfields

In system/setFieldsDict some regions are imposed where alpha.water is set to 1.

## potentialFoam
Although it is not necessary to impose a velocity field, for this case is gravity-driven, it is better to have a good initial condition for the velocity U. The potentialFoam utility allows us to impose a potential solution as the initial condition for U. However it cannot work with our custom boundary conditions variableHeightFlowRateInletVelocity or codedMixed. That is why some commands have to be executed to transform those BCs into fixedValue (inlet) and zeroGradient (outlet), execute potentialFoam, and then convert back those BCs into the desired ones.

```bash
cp 0/U.org 0/U
foamDictionary 0/U -entry "boundaryField.inlet"  -set "{ type fixedValue;  value uniform (8 0 0); }"
foamDictionary 0/U -entry "boundaryField.outlet"  -set "{ type zeroGradient; }"
rm -r log.potentialFoam
runApplication potentialFoam

foamDictionary 0/U \
  -entry "boundaryField.inlet" \
  -set "{ type variableHeightFlowRateInletVelocity; flowRate 25; alpha alpha.water; value uniform (0 0 0); }"
foamDictionary 0/U \
  -entry "boundaryField.outlet" \
  -set "{ type codedMixed; #include \"include/outletU\"; }"
```

## Other variables
The initial conditions for k, epsilon have been directly taken from the weirOverflow tutorial (further analysis is needed).

# Solution

The solver chosen for this case is the interFoam solver, which run with the PIMPLE algorithm. The appropriate turbulence model is the kEpsilon Estandar, which is the one used in the weirOverflow tutorial.

Although the case is a pseudo steady-state (constant inflow), there is no such thing as a steady-state solver for the interFoam solver, which is used in this case (this is due to the transient nature of the MULES algorithm, see more in 
[this forum](https://www.cfd-online.com/Forums/openfoam-solving/66758-steady-state-version-interfoam.html) ).
The method to speed up the first stage of the simulation is to rely on more stable numerical methods. In system/fvSchemes, some schemes have been changed from Gauss linear (from the weirOverflow tutorial) to more stable ones:
```cpp
gradSchemes
{     
    default  cellMDLimited Gauss linear 1.0; //Gauss linear;
}

divSchemes
{
    div(rhoPhi,U)  Gauss limitedLinearV 1.0; //Gauss linear;
    ...
}
```
Some of the available options are briefly explained in
[this video](https://www.youtube.com/watch?v=JlB6y8NSI20).

## Steady-state
The problem can be simplified to a steady-state solution, cand can be solved with the solver simpleFoam. The basic parameters for this solver are specified in the SIMPLE dictionary inside the system/fvSolution file

```cpp
SIMPLE
{
    nNonOrthogonalCorrectors 1;
    consistent yes;
    residualControl
    {
        p           1e-4;
        U           1e-5;
        "(k|omega)" 1e-5;
    }
}
```

It might be necessary to use some relaxation factors:

```cpp
relaxationFactors
{
    fields
    {
        p               0.35;    // try 0.2–0.4 if unstable
    }
    equations
    {
        U               0.7;    // try 0.3–0.7; lower = more stable, slower
        k               0.7;
        omega           0.7;
    }
}
```

# Postprocessing
Once the simulation is finished, a picture like this can be obtained from Paraview. It shows clearly the separation zones, recirculation and eddies which contribute to the drag and lift forces. 

<img src="https://github.com/LeoMdMzk/OpenFOAM8-applied/blob/main/images/ExternalBridge/ExternalBridge_SolutionContourP.png" width="700">

The force coefficient for this case is (at its maximum absolute value) 1.41 for drag and 1.43 for lift.