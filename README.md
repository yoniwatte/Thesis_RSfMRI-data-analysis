# Thesis_RSfMRI-data-analysis
Software needed: fMRIPrep, MELODIC in FSL and RStudio

Pipeline

The pipeline always starts with fMRIPrep, then continues with one of two options:

                      ┌─► minimal  : high-pass filter → smoothing
 Stage 1: fMRIPrep ───┤
                      └─► denoised : nuisance regression → high-pass filter → smoothing


Outputs go to derivatives/data_preprocessed_minimal/ or derivatives/data_preprocessed_full/.

Scripts

1. 
- step01_fmriprep.sh:	Submits one fMRIPrep job per subject (run with bash on the login node)
- fmriprep_script.sh:	Runs fMRIPrep 25.2.5 (Apptainer) for one subject, all sessions
- step02_preprocessing.sh:	Job script that runs the denoising for all subjects and sessions, for one pipeline (submit with qsub -v pipeline=minimalor pipeline=maximal)
- post_preprocessing.py:	Minimal + maximal denoising pipeline (Python + nilearn), motion QC (FD and RMSD per session, with information-only flags; no sessions excluded yet), and the MELODIC input list (all sessions)

Usage

Stage 1 — fMRIPrep

In step01_fmriprep.sh, set the subjects to run
In fmriprep_script.sh
Run ./step01_fmriprep.sh

Stage 2 — minimal or denoised

In step02_preprocessing.sh, choose the pipeline by (un)commenting the CHOOSE PIPELINE lines
Run ./step02_preprocessing.sh


