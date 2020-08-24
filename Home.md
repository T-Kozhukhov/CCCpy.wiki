Welcome to the CCCpy wiki! This wiki serves as the main docs and usage guide for CCCpy. 

# Getting Started
In this section we briefly go over the absolute basics of using CCCpy. We go over the file at ``scripts/demonstration.py`` as a tutorial to explain how general usage of CCCpy is envisioned. 

You can import the CCCpy library as per usual in Python (line 4). We can further import the utility functions in ``scripts/utilities.py`` (line 5), see the page [here](https://github.com/T-Kozhukhov/CCCpy/wiki/Python-Utilities-Documentation) for documentation on these functions. On line 7, we instantiate the CCCpy.System class. This class is the main interface used for running CCC simulations from Python. The class is designed to be used a single time per simulation - If you wish to run multiple simulations in sequence you can instantiate multiple System objects but it is strongly recommended to minimise the number of System objects you have within each scope. On line 8 there is a commented out line that makes CCC itself verbose, which is often helpful for debugging purposes. 

Lines 11 through to 26 set up the parameters for our CCC simulation. These parameters are chosen to exhibit active jamming behaviour (S Henkes, 2011). Note how line 12 is of a different format - This is because it uses one of the utility functions to set up experiment format directories and acts as a wrapper about several conventionally bound subroutines. 

Line 28 prepares the simulation. This tells CCC that all parameters for the system have been configured and will no longer be edited and the simulation can now be run at any time. This blocks further parameters for the system from being set. 

Finally, to run the simulation we prepare a for loop. Within, on line 32 we tell CCC to run the simulation for 250 time steps before dumping both visualisation .vtp files and particle data .csv files. Looping over this line will have CCC run 250 steps, dump data, and keep doing so until the end of the for loop running for a total of 250,000 time steps. 

# Comments on General Usage
More generally, the workflow of using CCCpy from Python is envisioned as such:
1. Import CCCpy
2. Set up parameters for the simulation
3. Call prepareSimulation() to lock in the simulation parameters ready for use
4. Call runSimulation() and auxillary functions as necessary

Documentation on the allowed Python calls can be found by calling ``help(CCCpy)`` after importing the module, which prints all member functions and their associated parameters. Note that for some reason the string type may sometimes be denoted as 'unicode' rather than 'string' within this built in documentation. When setting simulation parameter their names are very similar to the original CCC code. Similarly, simulation output is of a near identical format to CCC except for a few additions to make analysis easier. 

If you are competent with reading C++ then further information on each function can be found by investigating include/System.h and src/System.cpp as each Python call is bound to one of the public functions in the System class. 