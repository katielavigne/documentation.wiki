The [minc-bpipe-library](https://github.com/CobraLab/minc-bpipe-library) consists of a set of tools used to prepare and clean up MRI images for analysis. These tools include, but are not limited to: minc conversion (convert), bias field correction (n4correct), filtering (anlm_denoise, important for ultra high-field MRI datasets), cropping (cutneck), and brain extraction (beast). These instructions describe how to run bpipe on the high performance cluster [Niagara](https://docs.scinet.utoronto.ca/index.php/Niagara_Quickstart). 

In order to use Niagara you must:
1. [Apply for a CCDB account](https://alliancecan.ca/en/services/advanced-research-computing/account-management/apply-account)
1.  [Opt-in to Niagara](https://ccdb.computecanada.ca/services/opt_in)
1.  [Follow the CobraLab instructions](https://github.com/CoBrALab/documentation/wiki/Getting-Started-on-Niagara) to (i) login to Niagara, (ii) set up the CobraLab software modules, and (iii) upload your data to your scratch directory

# Organizing your files
Your files should be in a single folder (for each scan type) with filenames in the following convention: `prefix_subjectID_scantype.mnc (e.g., LAM_7001_1_T1.mnc)`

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

Load modules

`module load minc-toolkit minc-toolkit-extras`

Calculate total brain volume (in mm3s, excluding ventricles):

`collect_volumes.sh /path/to/bpipe/output/*brainvolume.mnc > TBV_brainvolumes.csv`

Total mask volume (in mm3s, including inner non-brain tissue, such as ventricles):

`collect_volumes.sh /path/to/bpipe/output/*cutneckapplyautocrop.beastmask.mnc > TBV_maskvolumes.csv`

For intracanial volume (ICV), we produce values relative to the MNI template (<1 = smaller than MNI, >1 = larger than MNI). Absolute values in mm3s could be calculated by multiplying these values by the MNI skull volume but this is not currently available. Calculating relative ICV uses xfm2det:

`xfm2det /path/to/bpipe/output/run*/*ICV.xfm > ICV_relative_to_MNI.txt`

# Quality Control

Within each BPIPE run folder, you will have several files, a QC folder and a lsq6 folder. First, you want to make sure that all subjects completed all preprocessing steps. Here is an example script, that will compare the output files with the input files and list the missing subjects and found output files in the terminal:

```
#!/bin/bash
# CHECK FOR BPIPE MISSING FILES AND OUTPUT TEXT
for file in `ls $SCRATCH/LAM/raw/T1w`
do
  if [ ! -f $SCRATCH/LAM/T1w-bpipe/run-*/$(basename ${file}).n4correct.anlm_denoise.cutneckapplyautocrop.beastmask.mnc ]; then
    echo ${file} incomplete...
    nfiles=$(find ${outdir} -name "${file}"* | wc -l)
    if [ ${nfiles} -eq 0 ]; then
      echo ...failed at first step.
    else
      echo ...files found:
      find ${outdir} -name "${file}"*
    fi
  fi
done
```

If one or more subjects failed preprocessing, you should examine the raw data as well as any output files to try to figure out the source of the issue. You can check the raw scan using Display (as during initial QC) and any QC notes to see if the scan is poor quality. If some bpipe processing steps worked, you can examine those output files (also with Display) to see where the problem occurred.
You can also copy the QC folder to your local machine (or view them in Niagara using xdg-open):

`mkdir $SCRATCH/LAM/bpipe/QC`

`cp $SCRATCH/LAM/bpipe/output/run-*/QC/*.jpg $SCRATCH/LAM/bpipe/QC`

Then `exit` out of Niagara and download to your local machine:

`scp -r username@niagara.computecanada.ca:/path/to/QC /path/on/local/machine`

Look through these QC images and focus on the red/pink mask to make sure (1) that it covers the entire brain and (2) that it doesn't include a lot of skull or other non-brain areas. Rate either 0 (fail), 1 (questionable), and 2 (pass).

# T2-weighted Processing

First run the T1-weighted images through bpipe as above. Then copy relevant files into their directories.

Create the directories:

`mkdir -p ${SCRATCH}/LAM/data/{T1-n4correct-cutneck,T2-corrected,beastmask,raw-t2}`

Copy T1-weighted cutneck files:

`find outputs -name *cutneckapplyautocrop.mnc -exec cp {} ${SCRATCH}/LAM/data/T1-n4correct-cutneck/ \;`

Copy T1-weighted mask files:

`find outputs -name *cutneckapplyautocrop.beastmask.mnc -exec cp {} ${SCRATCH}/LAM/data/beastmask/ \;`

Raw T2-weighted files should already be in the raw-t2 folder as described above. T2-corrected files will be created in the next step so no need to move any files to that directory.

Run intrasubject-N4_extract.sh:

```
#!/bin/bash
# Run intrasubject-N4_extract on T2-weighted images.

T2in="$SCRATCH/LAM/data/raw-t2"
T1n4="$SCRATCH/LAM/data/T1-n4correct-cutneck"
T1beast="$SCRATCH/LAM/data/beastmask"
T2out="$SCRATCH/LAM/data/T2-corrected"

for file in ${T2in}/*.mnc; do
  fname=${file##*/}
  sub=${fname::-7}
  echo intrasubject-N4_extract.sh ${file} ${T1n4}/${sub}* ${T1beast}/${sub}* ${T2out}/${sub}_T2_corrected.mnc >> T2_joblist.txt
done

#Remove lines with missing data
sed '/*/d' T2_joblist.txt > tmp.txt

#Output missing data
diff T2_joblist.txt tmp.txt > missingfiles.txt

# Clean up
mv tmp.txt T2_joblist.txt

# Run
module load cobralab

qbatch -N LAM_T2-bpipe --chunksize 20 --walltime=0:20:00 ${SCRATCH}/LAM/bpipe/t2/T2_joblist.txt
```

This script skips subjects missing T1w files and puts the relevant IDs into the "missingfiles.txt" file. Look at this file afterwards (or while the jobs are running) and try to determine why those files are missing.