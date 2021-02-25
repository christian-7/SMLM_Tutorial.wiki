<img align="right" src="https://github.com/christian-7/SMLM_Tutorial/blob/master/documentation/Grouping_Centriole.gif" width="300">
<img align="right" src="https://github.com/christian-7/SMLM_Tutorial/blob/master/documentation/Grouping_simMT.gif" width="27">

Grouping or merging localizations is a common procedure to reduce the effects of blinking. Since each molecule is detected multiple times, the position of the molecule is hidden in a scatter of localizations. To make a better estimate of the position of the molecule, the localizations can be grouped/merged into a single point. See the examples on the right. The left images shows a simulated microtubule, the right image shows a centriole particle. Both, before/after grouping.
 <br> <br>
To perform a grouping operation, the blinking needs to be characterized for example using the procedure described in [photophysics](https://github.com/christian-7/SMLM_Tutorial/wiki/2.-Photophysics).
 <br> <br>
The essential parameters to group your data are the **dark time** and the **localization precision**.

After obtaining these parameters, use the script [photophys_grouping.m](https://github.com/christian-7/SMLM_Tutorial/blob/master/2_photophysics/photophys_grouping.m) to group your localizations. 
