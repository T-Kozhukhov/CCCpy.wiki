Welcome to the CCCpy wiki! This wiki serves as the main docs and usage guide for CCCpy. 

# Getting Started
In this section we briefly go over the absolute basics of using CCCpy. We go over the file at ``scripts/demonstration.py`` as a tutorial to explain how general usage of CCCpy is envisioned. 

You can import the CCCpy library as per usual in Python (line 4). We can further import the utility functions in ``scripts/utilities.py`` (line 5), see the page [here](https://github.com/T-Kozhukhov/CCCpy/wiki/Python-Utilities-Documentation) for documentation on these functions. On line 7, we instantiate the CCCpy.System class. This class is the main interface used for running CCC simulations from Python. The class is designed to be used a single time per simulation - If you wish to run multiple simulations in sequence you can instantiate multiple System objects but it is strongly recommended to minimise the number of System objects you have within each scope. On line 8 there is a commented out line that makes CCC itself verbose, which is often helpful for debugging purposes. 

Lines 11 through to 26 set up the parameters for our CCC simulation. These parameters are chosen to exhibit active jamming behaviour (S Henkes, 2011). Note how line 12 is of a different format - This is because it uses one of the utility functions to set up experiment format directories and acts as a wrapper about several normally bound subroutines. 

Line 28 prepares the simulation. This tells CCC that all parameters for the system have been configured and will no longer be edited and the simulation can now be run at any time. This blocks further parameters for the system from being set. 

Finally, to run the simulation we prepare a for loop. Within, on line 32 we tell CCC to run the simulation for 250 time steps, dumping both visualisation .vtp files and particle data .csv files. Looping over this line will have CCC run 250 steps, dump data, and keep doing so until the end of the for loop. 