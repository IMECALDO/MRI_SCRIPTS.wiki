# Preprocess – folder organizing
Changed data to “.nii.gz” and organized them according to BIDS, calling `dcm2bids_caller.sh`.	

# Preprocess – BIDS validation
Validated BIDS with BIDS validator, also validated data by calling `do_gtkyd_check.tcsh`. Then did Quality Check with MRIQC.	

# Preprocess – N4 correction
Did N4 correction on anatomical images calling `N4correction.sh`.	

# Preprocess – Freesurfer recon
Did recon all with calling `freesurfer.sh`.	

# Preprocess – SSwarper
Did AFNI’s BET, calling `warper.sh`.

# Preprocess – Transform freesurfer data to SUMA
Transformed freesurfer data to SUMA, calling `freesurfer2SUMA.sh`.	
`/mnt/d/SAM-HED_RESTING_STATE/derivatives/freesurfer/sub-014/SUMA$ afni -niml & suma -spec std.141.sub-014_both.spec -sv sub-014_SurfVol.nii`

# Preprocess – pepolar fix
Corrected resting state data of subjects using pepolar data (from fmap) calling “topup_caller.sh”. Which clips the resting state file and fmap file, at the first 3 volumes, merges them, and applies fsl’s topup function, and saves the resting state data with suffix “_corr” (from now resting stated data will be this output).	

# Preprocess – afni_proc 
Generated scripts `afni_proc_1.sh`	
Ran scripts `afni_proc_2.sh`	

# Generate seed analysis for each subject
Ran script `Generate_seed.sh`	

# Generate mean seed analysis
Ran `ls sub-\*.rest.results/sub-\*.CORR-PCC_000_INDIV/WB_CORR_ROI_001+tlrc.HEAD`
then the output was included in "mean_connectivity"

# Calculate covariates
## Subjects list
`grep "subject" sub-*.rest.results/out.ss_review.*.txt | awk '{print $4}' | sed 's/\.rest//'`
## Global signal for covariate
`grep "GCOR" sub-\*.rest.results/out.ss_review.\*.txt | awk '{print $5}' > GCOR.txt`
## Sex/Age/Studies
`grep -f derivatives/afni_proc_good/subjects.txt bitacora.csv | awk -F',' '{print $5","$6","$7}' > Other_covs.txt`
## Join
`paste -d',' subjects.txt GCOR.txt Other_covs.txt > covariates.csv`
`tr ',' '\t' < covariates.csv > covariates.txt`

# Calculate brain mask from all subjects
`3dMean -prefix group_mask_mean.nii.gz sub-0\mask\*`

