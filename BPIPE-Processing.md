# Table of Contents
1. [Preamble](https://github.com/katielavigne/documentation/wiki/BPIPE-Processing#preamble)
1. [Organizing your Files](https://github.com/katielavigne/documentation/wiki/BPIPE-Processing#organizing-your-files)
1. [Setting up the BPIPE Pipeline](https://github.com/katielavigne/documentation/wiki/BPIPE-Processing#setting-up-the-bpipe-pipeline)
1. [(Optional) Modifying the standard pipeline](https://github.com/katielavigne/documentation/wiki/BPIPE-Processing#optional-modifying-the-standard-pipeline)
1. [Create and Run Batch Script](https://github.com/katielavigne/documentation/wiki/BPIPE-Processing#create-and-run-batch-script)
1. [Calculate Total Brain Volume & Intracranial Volume](https://github.com/katielavigne/documentation/wiki/BPIPE-Processing#calculate-total-brain-volume-and-total-intracranial-volume)
1. [Quality Control](https://github.com/katielavigne/documentation/wiki/BPIPE-Processing#quality-control)
1. [T2-weighted Processing](https://github.com/katielavigne/documentation/wiki/BPIPE-Processing#t2-weighted-processing)

## Preamble
The [minc-bpipe-library](https://github.com/CobraLab/minc-bpipe-library) consists of a set of tools used to prepare and clean up MRI images for analysis. These tools include, but are not limited to: minc conversion (convert), bias field correction (n4correct), filtering (anlm_denoise, important for ultra high-field MRI datasets), cropping (cutneck), and brain extraction (beast). These instructions describe how to run bpipe on the high performance cluster [Niagara](https://docs.scinet.utoronto.ca/index.php/Niagara_Quickstart). 

In order to use Niagara you must:
1. [Apply for a CCDB account](https://alliancecan.ca/en/services/advanced-research-computing/account-management/apply-account)
1. [Opt-in to Niagara](https://ccdb.computecanada.ca/services/opt_in)
1. [Follow the CobraLab instructions](https://github.com/CoBrALab/documentation/wiki/Getting-Started-on-Niagara) to (i) login to Niagara and (ii) set up the CobraLab software modules

## Organizing your files
To simplify your code, all files of the same scan type (e.g., T1-weighted, T2-weighted) should be in a single directory. All files should also be named in the following convention: `prefix_subjectID_scantype.mnc`. For example, if your study is called "ABC", your subject ID is 101, and your scan type is T1-weighted, the filename would be `ABC_101_T1.mnc`.

In this example, we have a main study directory `ABC`, with subdirectories `t1w` for T1-weighted images and `t2w` for T2-weighted images.
```
-ABC
--t1w
---ABC_101_T1.mnc
---ABC_102_T1.mnc
---ABC_103_T1.mnc
--t2w
---ABC_101_T2.mnc
---ABC_102_T2.mnc
---ABC_103_T2.mnc
```

This structure can be easily created with the `mkdir` command: `mkdir -p ${SCRATCH}/ABC/{t1w,t2w}`. Follow the [CobraLab instructions](https://github.com/CoBrALab/documentation/wiki/Getting-Started-on-Niagara) for moving files to and from Niagara.

## Setting up the BPIPE Pipeline
Clone the bpipe library:
```
git clone https://github.com/CobraLab/minc-bpipe-library.git $SCRATCH/minc-bpipe-library
```

Delete the config file: 
```
rm $SCRATCH/minc-bpipe-library/bpipe.config
```

***
### (Optional) Modifying the standard pipeline
* Create a backup of the standard pipeline:
```
cp $SCRATCH/minc-bpipe-library/minc-library.bpipe $SCRATCH/minc-bpipe-library/minc-library.bpipe_orig
```
* Modify the pipeline: 
```
nano $SCRATCH/minc-bpipe-library/minc-library.bpipe
```
* Scroll to the end of the file that has opened in the terminal. Modify the last section to include/exclude preprocessing steps you need. Then save (Ctrl+o then Enter) and close (Ctrl+x) the file. See all BPIPE processing steps [here](https://github.com/CoBrALab/minc-bpipe-library/blob/master/minc-library.bpipe).
***

## Create and Run Batch Script
First create an output directory for the files that will be created from bpipe and change your working directory to the newly created one: 
```
mkdir -p $SCRATCH/ABC/bpipe
cd $SCRATCH/ABC/bpipe
```

Generate a job list which will tell Niagara which commands to run (modify `$SCRATCH/ABC/t1w/*.mnc` if you have a different directory structure):
```
$SCRATCH/minc-bpipe-library/bpipe-batch.sh $SCRATCH/minc-bpipe-library/pipeline.bpipe $SCRATCH/ABC/t1w/*.mnc > $SCRATCH/ABC/bpipe/bpipe_joblist
```

* Note: If you are using NIFTI images (.nii) replace `*.mnc` above with `*.nii` and make sure to use the `convert` option in `minc-library.bpipe` (it is part of the default pipeline).

Load required modules:
```
module load cobralab
```

Run pipeline with qbatch:
```
qbatch -N bpipe --chunksize 1 --walltime=8:00:00 ${SCRATCH}/ABC/bpipe/bpipe_joblist
```

You can check up on your job with `squeue -u $USER` or simply `sq`. Once preprocessing is complete (may take a few days depending on number of files and priority), your files will be in the `bpipe` directory under several different `run-*` folders.

## Calculate Total Brain Volume and Total Intracranial Volume
Load required modules:
```
module load minc-toolkit minc-toolkit-extras
```

Calculate total brain volume (in mm3s, excluding ventricles):
```
collect_volumes.sh $SCRATCH/ABC/bpipe/run-*/*brainvolume.mnc > TBV_brainvolumes.csv
```

Calculate total mask volume (in mm3s, including inner non-brain tissue, such as ventricles):
```
collect_volumes.sh $SCRATCH/ABC/bpipe/run-*/*cutneckapplyautocrop.beastmask.mnc > TBV_maskvolumes.csv
```

For intracanial volume (ICV), we produce values relative to the MNI template (<1 = smaller than MNI, >1 = larger than MNI). Absolute values in mm3s could theoretically be calculated by multiplying these values by the MNI skull volume but this is not currently available. Calculating relative ICV uses xfm2det:
```
xfm2det $SCRATCH/ABC/bpipe/run-*/*ICV.xfm > ICV_relative_to_MNI.txt
```

## Quality Control
Within each `bpipe/run-*` directory, you will have several files, a QC directory and a lsq6 directory. First, you want to make sure that all subjects completed all preprocessing steps. Here is an example script, that will compare the output files with the input files and list the missing subjects and found output files in the terminal:

```
#!/bin/bash
# CHECK FOR BPIPE MISSING FILES AND OUTPUT TEXT

t1dir="$SCRATCH/ABC/t1w" # modify if different directory structure
bpipedir="$SCRATCH/ABC/bpipe" # modify if different directory structure

for file in `ls ${t1dir}`
do
  if [ ! -f ${bpipedir}/run-*/$(basename ${file}).n4correct.anlm_denoise.cutneckapplyautocrop.beastmask.mnc ]; then
    echo ${file} incomplete...
    nfiles=$(find ${bpipedir} -name "${file}"* | wc -l)
    if [ ${nfiles} -eq 0 ]; then
      echo ...failed at first step.
    else
      echo ...files found:
      find ${bpipe} -name "${file}"*
    fi
  fi
done
```

Create this file with `nano $SCRATCH/checkbpipe.sh` and copy/paste the above, save with Ctrl+o, Enter, and exit with Ctrl+x. Then make the file executable with `chmod +x $SCRATCH/checkbpipe.sh` and run it with `./checkbpipe.sh`, making sure your present working directory (`pwd`) is the same as the one where this file is located.

If one or more subjects failed preprocessing, you should examine the raw data as well as any output files to try to figure out the source of the issue. You can check the raw scan using [Display](https://www.bic.mni.mcgill.ca/software/Display/Display.html) and consult any QC notes to see if the scan is poor quality. If some bpipe steps worked, you can examine those output files (also with Display) to see where the problem occurred.
You can also copy the QC folder to your local machine (or view them in Niagara using xdg-open):

To create a QC folder and download the .jpg outputs:
```
mkdir $SCRATCH/ABC/bpipe/QC
cp $SCRATCH/ABC/bpipe/run-*/QC/*.jpg $SCRATCH/ABC/bpipe/QC
```

Then `exit` out of Niagara and download to your local machine (replace with appropriate username and paths):
```
scp -r username@niagara.computecanada.ca:/path/to/QC /path/on/local/machine
```

Look through these QC images and focus on the red/pink mask to make sure (1) that it covers the entire brain and (2) that it doesn't include a lot of skull or other non-brain areas. Rate either 0 (fail), 1 (questionable), and 2 (pass).

## T2-weighted Processing

First run the T1-weighted images through bpipe as above. Then copy relevant files into their directories as described below.

Create the directories:
```
mkdir -p ${SCRATCH}/ABC/{t1w-n4correct-cutneck,t2-corrected,beastmask,t2w}
```

Copy T1-weighted cutneck files:
```
find $SCRATCH/ABC/bpipe -name *cutneckapplyautocrop.mnc -exec cp {} ${SCRATCH}/ABC/t1w-n4correct-cutneck/ \;
```

Copy T1-weighted mask files:
```
find $SCRATCH/ABC/bpipe -name *cutneckapplyautocrop.beastmask.mnc -exec cp {} ${SCRATCH}/ABC/beastmask/ \;
```

Raw T2-weighted files should already be in the `t2w` folder as described above. T2-corrected files will be created in the next step so no need to move any files to that directory.

Create (`nano t2bpipe.sh`), make executable (`chmod +x t2bpipe.sh`) and run (`./t2bpipe.sh`) intrasubject-N4_extract:
```
#!/bin/bash
# Run intrasubject-N4_extract on T2-weighted images.

T2in="$SCRATCH/ABC/t2w"
T1n4="$SCRATCH/ABC/t1w-n4correct-cutneck"
T1beast="$SCRATCH/ABC/beastmask"
T2out="$SCRATCH/ABC/t2-corrected"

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

qbatch -N t2_bpipe --chunksize 20 --walltime=0:20:00 ${SCRATCH}/LAM/bpipe/t2/T2_joblist.txt
```

This script skips subjects missing T1w files and puts the relevant IDs into the "missingfiles.txt" file. Look at this file afterwards (or while the jobs are running) and try to determine why those files are missing.