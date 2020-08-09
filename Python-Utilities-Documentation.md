This page details the utility functions included in the repo at ``scripts/utilities.py`` and how they are intended to be used. 

### ``smartMkDir(dir)`` 
A helper function designed to only make directories if they don't exist. Used in ``setExperimentDirectory``. 

Parameters: 
1. ``dir`` (string) - The directory to create. 

Intended usage: ``smartMkDir("./Dir_Name")``

### ``setExperimentDirectory(s, pathToDir, dumpingType, singleDumpID)``
A function to set up the system to dump in "experiment style" directories - Such directories have each experiment run within a single folder, containing seperate folders for .vtp files and particle data dumps. Returns the modified CCCpy.System object.

Parameters:
1. ``s`` (CCCpy.System) - The System object you wish to edit.
2. ``pathToDir`` (string) - The path to the root experiment directory you wish to create. Final '/' character must be included.
3. ``dumpingType`` (int) - Specifies what type of particle data dumping you wish to set up. Options include the following:
* ``dumpingType = 0`` - No particle dumping at all.
* ``dumpingType = 1`` - Multi-file particle dumping that gives information on all particles.
* ``dumpingType = 2`` - Single file particle dumping for a single particle. Target particle ID specified by ``singleDumpID``.
4. ``singleDumpID`` (int) - Only used for ``dumpingType=2``. Specified the target particle ID for single file dumping. 

Intended usage: ``s=setExperimentDirectory(s, "path", 1, 0)``

### ``setNoFromDensity(s, density, L_x, L_y, meanR, sigmaR, v_0, sigmaV, massRadiusRatio, periodic, overlapRatio)``
A function designed to set the number of particles in the simulation to match a certain density for certain boundary dimensions. Similar to ``setBoxFromDensity()``. Returns the modified CCCpy.System object.

Parameters:
1. ``s`` (CCCpy.System) - The System object you wish to edit
2. ``density`` (double) - The intended particle density for the system.
3. ``L_x`` (double) - The horizontal length of the system boundary.
4. ``L_y`` (double) - The vertical length fo the system boundary.
5. ``meanR`` (double) - The mean radius of particles. 
6. Remaining parameters are the same as those used in CCCpy.System.setParamParticleProperties() and CCCpy.System.setParamBoundaryInformation().

Intended usage: Similar to ``setExperimentDirectory()`` above.

### ``setBoxFromDensity(s, density, N, meanR, sigmaR, v_0, sigmaV, massRadiusRatio, periodic, overlapRatio)``
A function designed to set the size of the boundary box in the simulation to match a certain density for certain number of particles. Similar to ``setNoFromDensity()``. Returns the modified CCCpy.System object.

Parameters:
1. ``s`` (CCCpy.System) - The System object you wish to edit
2. ``density`` (double) - The intended particle density for the system.
3. ``N`` (double) - The intended number of particles for the system.
4. ``meanR`` (double) - The mean radius of particles. 
5. Remaining parameters are the same as those used in CCCpy.System.setParamParticleProperties() and CCCpy.System.setParamBoundaryInformation().

Intended usage: Similar to ``setExperimentDirectory()`` above.