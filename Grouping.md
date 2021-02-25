<img align="right" src="https://github.com/christian-7/SMLM_Tutorial/blob/master/documentation/Grouping_Centriole.gif" width="300">
<img align="right" src="https://github.com/christian-7/SMLM_Tutorial/blob/master/documentation/Grouping_simMT.gif" width="27">

Grouping or merging localizations is a common procedure to reduce the effects of blinking. Since each molecule is detected multiple times, the position of the molecule is hidden in a scatter of localizations. To make a better estimate of the position of the molecule, the localizations can be grouped/merged into a single point.  <br> <br>
_See the examples on the right. The left image shows a simulated microtubule, the right image shows a centriole particle. Both, before/after grouping._
 <br> <br>
To perform a grouping operation, the blinking needs to be characterized for example using the procedure described in [photophysics](https://github.com/christian-7/SMLM_Tutorial/wiki/2.-Photophysics).
 <br> <br>
The essential parameters to group your data are the **dark time** and the **localization precision**.

After obtaining these parameters, use the script [photophys_grouping.m](https://github.com/christian-7/SMLM_Tutorial/blob/master/2_photophysics/photophys_grouping.m) to group your localizations. 


***


### smartMerging

<img align="left" src="https://github.com/christian-7/SMLM_Tutorial/blob/master/documentation/workflow1-03.png" width="200">

### smartMerge workflow
1. initial tracking to identify molecule candidates
2. calculate the probability for each localization to be part of a molecule 
3. calculate the probability-weighted center of each track
4. generate a photon-weighted 2D histogram
 
<br> <br> 

<img align="left" src="https://github.com/christian-7/SMLM_Tutorial/blob/master/documentation/workflow1-02.png" width="500">

<br> <br> <br> <br>  <br> <br> <br> <br>  <br> <br> <br> <br>  <br> <br> <br> <br>  <br> <br> 

### simulated example 

<img align="left" src="https://github.com/christian-7/SMLM_Tutorial/blob/master/documentation/cent3.png" width="1000">

