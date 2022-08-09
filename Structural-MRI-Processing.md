Several different morphometrics can be extracted from structural magnetic resonance imaging (MRI) data, including volume, cortical thickness, and surface area. Below are instructions for several pipelines used at McGill and the Douglas Research Centre. Many of these pipelines are provided by the [CobraLab](https://github.com/CoBrALab) (PI: Mallar Chakravarty) and the [ACELab](https://github.com/aces) (PI: Alan Evans) so please consult their documentation as well.

### [BPIPE PROCESSING](https://github.com/katielavigne/documentation/wiki/BPIPE-Processing)
(Pre-)Processing pipeline to convert scans to minc format, correct for intensity non-uniformities, and create brain masks, among other things.

**External documentation**
* [minc-bpipe-library](https://github.com/CoBrALab/minc-bpipe-library)

### [CIVET](https://github.com/katielavigne/documentation/wiki/CIVET-Processing)
Surface-based metrics (surface-based volume, cortical thickness, and surface area) are calculated with [CIVET](https://github.com/aces/CIVET_Full_Project) through the [CBRAIN](https://portal.cbrain.mcgill.ca/login) platform. You may also run CIVET via command line on the Douglas Cerebral Imaging Centre or Compute Canada compute nodes.

**External documentation**
* [CIVET Manual](https://www.bic.mni.mcgill.ca/ServicesSoftware/CIVET-2-1-0-Table-of-Contents)
* [CBRAIN User Manual](https://portal.cbrain.mcgill.ca/doc/manual/manual.html)
* [CIVET Command Line Instructions](https://github.com/CobraLab/documentation/wiki/Cortical-Thickness-&-Surface-Analysis-with-CIVET) (via CobraLab)

### [MAGeT](https://github.com/katielavigne/documentation/wiki/MAGeT-Processing)
Volume-based metrics (for us, this is mainly volume of the hippocampus and its subfields) are calculated using the [MAGeTbrain](http://cobralab.ca/software/MAGeTbrain/) algorithm.

**External documentation**
* [MAGeTbrain](https://github.com/CoBrALab/MAGeTbrain)
* [Atlases](https://github.com/CoBrALab/atlases)
* [Wiki](https://github.com/CobraLab/documentation/wiki/MAGeTBrain)

### [Quantitative T1 Sampling](https://github.com/katielavigne/documentation/wiki/Quantitative-T1-Sampling)
Scripts for computing quantitative T1 (MP2RAGE) values for MAGeT labels and CIVET surfaces.

**External documentation**
* [CobraLab Surface Sampling](https://github.com/CobraLab/documentation/wiki/Surface-Sampling-Using-CIVET-surfaces)

### FreeSurfer (coming soon)


