<img align="left" src="https://github.com/christian-7/SMLM_Tutorial/blob/master/documentation/WF_STORM_Transition2.gif" width="410">
<img align="center" src="https://github.com/christian-7/SMLM_Tutorial/blob/master/documentation/A549_Phall_1_zoom.gif" width="410">

 <br>

## Localization <img align="right" src="https://github.com/christian-7/SMLM_Tutorial/blob/master/documentation/Loc_pipeline.png" width="250">

Data processing in SMLM starts with localizing the single-molecule blinking event. As shown in the example above, after a typical acquisition you will have an image stack with raw camera frames, each containing a number of emitting molecules. In the simplest case, the localizer algorithm first segments molecule candidates using a filter (e.g. local maximum), then performs a 2D Gaussian fitting to determine the center of the PSF. Importantly, the second step then reaches sub-pixel accuracy eventually allowing localization at nanometer precision.   

Even though this process seems trivial, the performance of a localizer can vary dramatically and many excellent implementations have been developed. All with their own subtleties and specialties. An overview, comparison and benchmarking can be found on the websites of the [SMLM software challenge](http://bigwww.epfl.ch/smlm/index.html#&panel1-1). Since this might be overwhelming at first and many of these software require some programming experience, in the [Software](https://github.com/christian-7/SMLM_Tutorial/wiki/5.-Software) section I give a few options to get you started. 

## Correction

Following the localization step, the dataset needs to be corrected for sample drift. Since SMLM acquisitions can take a while, the sample will drift during the experiment. While axial drift can often be compensated using an automatic focus-lock system, lateral drift is usually evident after a few thousand frames due to the nanometer precision of the localization. There are two simple ways to correct for lateral sample drift, one is software-based, the other one uses fiducial markers (beads) to track and subsequently correct the lateral drift. Both are explained in the section about [drift correction](https://github.com/christian-7/SMLM_Tutorial/wiki/Drift-Correction). 

## Filtering

Filtering then concludes the initial data processing. Simply speaking, low-quality localization need to be removed to achieve a high-quality representation of your SMLM dataset. Standard filters include:

* number of photons - remove localization with too few photons  <br>
* Min/Max sigma - remove out of focus localizations <br>
* uncertainty - remove localization with high uncertainty <br>
* frames - remove localization from high-density periods, i.e. if a pre-bleach was required and recorded 

## Rendering

Images in SMLM are reconstructions of the localization data into a pixelated format. The simplest way to render an image is to bin the data into a 2D histogram. Since each localization is measured with a certain precision (i.e. the localization precision) this needs to be taken into account. Thus each binned localization is blurred using a gaussian filter with the width according to the localization precision.
 <br> <br>
Taken together, an SMLM reconstruction represents a probability map of the positions of all the molecules within the sample. 
 <br> <br>
An important parameter is the pixel size. Although in SMLM we achieve nanometer precision, we might not have enough localizations (density) to populate all pixels within an image adequately (undersampling). Conversely, we don't want to lose resolution by choosing a too-large pixel size. Typically, choosing the pixel size around the localization precision (10-20 nm) is a good starting point.  

<img align="right" src="https://github.com/christian-7/SMLM_Tutorial/blob/master/documentation/U2OS_2D_Phal_A647_oN_30ms_gain200_Glox_1_10nmpxl.png" width="410">


<img align="right" src="https://github.com/christian-7/SMLM_Tutorial/blob/master/documentation/U2OS_2D_Phal_A647_oN_30ms_gain200_Glox_1_10nmpxl_Gaussian.png" width="410">

10 nm pxl size / 10 nm pxl size, gaussian blur

<img align="right" src="https://github.com/christian-7/SMLM_Tutorial/blob/master/documentation/U2OS_2D_Phal_A647_oN_30ms_gain200_Glox_1_40nmpxl.png" width="410">

<img align="right" src="https://github.com/christian-7/SMLM_Tutorial/blob/master/documentation/U2OS_2D_Phal_A647_oN_30ms_gain200_Glox_1_160nmpxl.png" width="410">

40 nm pxl size / 160 nm pxl size, gaussian blur