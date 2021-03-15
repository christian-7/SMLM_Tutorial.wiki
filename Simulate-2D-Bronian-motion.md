### Simulate 2D Brownian motion 
<img align="right" src="https://github.com/christian-7/SMLM_Tutorial/blob/master/documentation/out.gif" width="400"> The script `random_walk_w_confinement_fixed_wells.mat` simulates a 2D Brownian motion, also called a random walk. Following Einsteins equation, displacements follow a Gaussian PDF with standard deviation given by `k = sqrt(2 * D * dt)` with _D_ being the diffusion coefficient and _dt_ the time step. 
<br> <br> 
The script further offers the possibility to add areas of confinement to the trajectory. These are simply regions with a different diffusion coefficient _D_conf_ (see below). Such trajectories can serve to test and calibrate means to identify confinements such as the confinement index. Look [here](https://github.com/christian-7/SMLM_Tutorial/wiki/SPT-processing) for more details.   

**The input parameters are:** 

* D           = 0.041;                        % diffusion coefficient, um2/s 
* D_conf      = D/100;                        % diffusion coefficient in confined areas, ?m2/s
* dwell_time  = 100;                          % time the particle stays in the confined area
* start       = [0 0];                        % starting coordinates
* num_steps   = 400;                          % number of time steps                   
* dt          = 0.5;                          % interval between time steps, seconds
* dx          = 1;                            % pixel size, um
* segment     = 30;                           % Sm, segment length in frames see [(Simson, Biophys J, 1995)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1236327/) for details

### Output from the script  <img align="right" src="https://github.com/christian-7/SMLM_Tutorial/blob/master/documentation/Sim_RW.png" width="400">

The script first calculates a random walk according to the defined parameters and displays the result including the two set confinement regions (red circles). Note that the confinement is set according to time, not space, i.e that particle will enter after a defined number of time steps and after leaving can not re-enter. To produce such a more realistic trajectory would require a modified script. 
<br> <br> 
The following cell provides the option to save the trajectory as an animated plot such as the examples shown here. 
<br> <br> 
The next part calculates the confinement index according to [(Simson, Biophys J, 1995)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1236327/). The algorithm scans the trajectory searching for periods in which the molecule remains in a region considerably longer than expected for (free) Brownian motion. An input parameter is thus the diffusion coefficient as well as the radius of the confined region.    

<img align="left" src="https://github.com/christian-7/SMLM_Tutorial/blob/master/documentation/Sim_RW_1.png" width="900">
<img align="left" src="https://github.com/christian-7/SMLM_Tutorial/blob/master/documentation/Sim_RW_2.png" width="900">
