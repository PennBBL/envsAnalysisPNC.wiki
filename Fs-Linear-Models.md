# FS Linear Models for PNC ENVs Analysis

## Overview of directory structure 
WD: /data/joy/BBL/projects/envsMeduAnalysis/fs_analysis

Subjects directory: /data/joy/BBL/studies/pnc/processedData/structural/freesurfer53

General scripts: /data/joy/BBL/projects/envsMeduAnalysis/envsAnalysisPNC

## Scripts breakdown
Directory: /data/joy/BBL/projects/envsMeduAnalysis/envsAnalysisPNC

1. FS_GLM_EnvsPncAnalysis.sh
* This is the script used to make the linear model
* Inputs
demographics: /data/joy/BBL/projects/envsMeduAnalysis/fs_analysis/subjectLists/n1375_demos_20170717.csv
* About this script:
This script is used to run linear models on a group of subjects that have been previously run through freesurfer.
 
2. FS_GLM_designMatrix.R
* Called by the FS_GLM_EnvsPncAnalysis.sh script to create the design matrix and contrast files
* Output:

  subjlist.txt: list of all bblid/datexscanid identifiers

  contrast#.mat: ASCII text file with the contrast matrix (test hypotheses)

  design_colnames.txt: column names for contrast files (for clarification)
  
  X.mat: design matrix