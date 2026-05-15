`fsl` – opens main FSL  

`fsleyes` – opens fsleyes  

`fslhd` - gives detailed information of nii.gz files  

`Bet/bet` - brain extraction toolbox (main/script) 
 
`Renderhighres` – converts image to standard space  

`fslmaths <file_input.nii.gz> -thr 0.1 -bin <file_output.nii.gz>` – creates binary mask

`fslmaths <file_input_1.nii.gz> -add <file_input_2.nii.gz> <file_output.nii.gz>` - joins two files

`fslmeants -i <file_input.nii.gz> -o <file_output.txt> -m <mask_input.nii.gz>` - gets avg timeseries of file input through the mask

`fslroi – <file_input.nii.gz> <file_output.nii.gz> <more>` - clips data  

`fslmerge -dimension <file_output.nii.gz> < file_input_1.nii.gz >< file_input_2.nii.gz >` - concatenates 2 files

#FSLEYES
Tools - Resample Image - "Resample image"
Settings - Atlases - Show