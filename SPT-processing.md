
In this section, we will further process the tracking results (i.e. the trajectories) from [sptPALM](https://github.com/christian-7/SMLM_Tutorial/wiki/4.-Tracking) to retrieve some basic parameters describing the particle dynamics. 
<br> <br>
A common - if not the most common - analysis starts with calculating the so-called **mean square displacement (MSD)**. 
<br> <br>
<img align="right" src="https://github.com/christian-7/SMLM_Tutorial/blob/master/documentation/MSD_2.png" width="300"> 
<img align="right" src="https://github.com/christian-7/SMLM_Tutorial/blob/master/documentation/MSD_1.png" width="300"> 
The MSD `<r^2>` describes the average of the squared distances between a trajectory's start and end position for all time lags (delta t). It is an important parameter since, from inspection of the MSD plot, one can obtain information about the type of the motion of a particle. This type of movement can then be used for data interpretation in a biological context. The following types of movement can be identified from the MSD plot and/or from fitting the MSD vs. lag time plot. See the schematic on the right (Taken from [Ruthardt, Mol Ther, 2011](https://linkinghub.elsevier.com/retrieve/pii/S1525001616324868)). 
<br> <br>
### MSD analysis
To calculate the mean square displacement, I am using a public Github repository, the [MSDanalyzer](https://tinevez.github.io/msdanalyzer/). The MSDanalyzer repository is very worth going through. It provides the Matlab codes to analyze particle tracking data as well as some background information as well as a simulator function. The script `calculate_MSD.m` allows very simple interaction with MSDanalyzer and is the starting point of our further analysis. At the end you'll get something like this, which will appear in the matlab command window and informs about the calculated diffusion coefficients. 

`Estimating D through linear weighted fit of the mean MSD curve.
D = 4.620e-03 with 95% confidence interval [ 4.115e-03 - 5.126e-03 ].
Goodness of fit: R² = 0.968. 
Fitting 91 curves of MSD = f(t), taking only the first 25% of each curve... Done.
Estimation of the diffusion coefficient from linear fit of the MSD curves:
D = 0.0256 +/- 0.0359 (mean +/- std, N = 6)`
<br> <br>

<img align="right" src="https://github.com/christian-7/SMLM_Tutorial/blob/master/documentation/TrackingPP_1.png" width="900"> 

You'll see an overlay of all MSD curves (for each individual track) together with the average curve on the right. Note that with increasing lag time, fewer data points are available which leads to increased uncertainty of the MSD values. The diffusion coefficient is thus measured by performing a linear fit of only the first part of the MSD curve. 

At the end of `calculate_MSD.m` open the script `tracks_post_processing.m` without clearing the workspace.
<br> <br>
This short script produces three outputs. 

1. A side-by-side view of mobile and immobile trajectories along with a rendered representation of the corresponding localizations. 
2. A histogram of the diffusion coefficients
3. Two separate MSD plots for mobile and immobile trajectories. 
<br> <br>
Note that the script uses a threshold to discriminate mobile from immobile.

<img align="right" src="https://github.com/christian-7/SMLM_Tutorial/blob/master/documentation/TrackingPP_7.png" width="900"> 
<img align="left" src="https://github.com/christian-7/SMLM_Tutorial/blob/master/documentation/MSD_merged.001.png" width="900"> 

### Analyze confinement <img align="right" src="https://github.com/christian-7/SMLM_Tutorial/blob/master/documentation/Video_S1.gif" width="500"> 

Particles or molecules often don't freely diffuse in a cellular environment. Due to the complexity and density of cellular organelles or the cytoplasm, molecules interact and bind frequently to other cellular components. This might lead to a transient immobilization and can be observed when inspecting the molecules trajectory or the MSD vs. time plot.
<br><br>
To identify such confined periods, I have used the so-called confinement index, which was described previously [(Simson, Biophys J, 1995)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1236327/). The algorithm scans the trajectory searching for periods in which the molecule remains in a region considerably longer than expected for (free) Brownian motion. An input parameter is thus the diffusion coefficient as well as the radius of the confined region.      
<br><br>
To get a better idea about transient confinement and calibrate the confinement index, simulating a few trajectories might be a good starting point. The simulation section allows to the generation of 2D trajectories with or without confinement. 

