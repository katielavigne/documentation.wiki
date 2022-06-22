Surface-based metrics (surface-based volume, cortical thickness, and surface area) are calculated with [CIVET](https://www.bic.mni.mcgill.ca/ServicesSoftware/CIVET-2-1-0-Table-of-Contents) through the [CBRAIN](https://portal.cbrain.mcgill.ca/login) platform. You may also run CIVET via command line on the Douglas Cerebral Imaging Centre or Compute Canada compute nodes (see instructions [here](https://github.com/CobraLab/documentation/wiki/Cortical-Thickness-&-Surface-Analysis-with-CIVET) from the Cobra Lab). The current CIVET version (as of April 1st, 2020) is 2.1.1. The major changes from 2.1.1 to 2.1.0 is as described [here](https://www.bic.mni.mcgill.ca/ServicesSoftware/CIVET-2-1-0-Introduction): 

N3 intensity normalization: Normalize the T1w input scan prior to N3 corrections such that the N3 corrected image is invariant to scaling of the image. For example, N3(2*T1w) = 2*N3(T1w). This appears trivial, but this was not the case with the algorithm implemented in N3 (working in log space). Note that intensity normalization prior to N3 will change the cortical thickness results for CIVET compared to the previous version 2.1.0.

***This means that data processed with older versions of CIVET should NOT be combined/compared with data processed with newer versions of CIVET***

1. Via CBRAIN/NeuroHub

  a. Register for CBRAIN/NeuroHub account

  b Copy files to CBRAIN Data Provider

  c. Create Project

  d. Copy/Register files

  e. Select Files & Launch CIVET

2. Via Digital Research Alliance of Canada

  a. Login to Niagara

  