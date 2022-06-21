The [minc-bpipe-library](https://github.com/CobraLab/minc-bpipe-library) consists of a set of tools used to prepare and clean up MRI images for analysis. These tools include, but are not limited to: minc conversion (convert), bias field correction (n4correct), filtering (anlm_denoise, important for ultra high-field MRI datasets), cropping (cutneck), and brain extraction (beast). These instructions describe how to run bpipe on the high performance cluster [Niagara](https://docs.scinet.utoronto.ca/index.php/Niagara_Quickstart). 

In order to use Niagara you must:
1. [Apply for a CCDB account](https://alliancecan.ca/en/services/advanced-research-computing/account-management/apply-account)
1.  [Opt-in to Niagara](https://ccdb.computecanada.ca/services/opt_in)
1.  [Follow the CobraLab instructions](https://github.com/CoBrALab/documentation/wiki/Getting-Started-on-Niagara) to (i) login to Niagara, (ii) set up the CobraLab software modules, and (iii) upload your data to your scratch directory

# Organizing your files
Your files should be in a single folder (for each scan type) with filenames in the following convention: prefix_subjectID_scantype.mnc (e.g., LAM_7001_1_T1.mnc).

# Setting up the BPIPE Pipeline
Clone the bpipe library:

`cd $SCRATCH`

`git clone https://github.com/CobraLab/minc-bpipe-library.git`

Delete the config file: 

`rm $SCRATCH/minc-bpipe-library/bpipe.config`

Create a backup of the pipeline: 

`cp $SCRATCH/minc-bpipe-library/minc-library.bpipe $SCRATCH/minc-bpipe-library/minc-library.bpipe_orig`

Modify the pipeline: 

`nano $SCRATCH/minc-bpipe-library/minc-library.bpipe`
* Scroll to the end of the file that has opened in the terminal. Modify the last section to include/exclude preprocessing steps you need. Then save (Ctrl+o then Enter) and close (Ctrl+x) the file. See all BPIPE processing steps [here](https://github.com/CoBrALab/minc-bpipe-library/blob/master/minc-library.bpipe).

# Create and Run Batch Script

First create an output directory for the files that will be created from bpipe and change your working directory to the newly created one: 

`mkdir -p $SCRATCH/bpipe`

`cd $SCRATCH/bpipe`

Generate a job list which will tell Niagara which commands to run:

`$SCRATCH/minc-bpipe-library/bpipe-batch.sh $SCRATCH/minc-bpipe-library/pipeline.bpipe /path/to/*.mnc > $SCRATCH/bpipe/bpipe_joblist`

* Note: If you are using NIFTI images (.nii) replace .mnc above with .nii and use the convert option.

Load modules required for bpipe processing:

`module load cobralab/2019b`

Run pipeline with qbatch:

`qbatch -N bpipe --chunksize 1 --walltime=8:00:00 ${SCRATCH}/bpipe/bpipe_joblist`

You can check up on your job with `squeue -u your_username` or simply `sq`. Once preprocessing is complete (may take a few days), your files will be in the bpipe-outputs directory under several different `run-*` folders.

# Calculate Total Brain Volume and Total Intracranial Volume
(coming soon)
# Quality Control
(coming soon)
# T2-weighted Processing
(coming soon)