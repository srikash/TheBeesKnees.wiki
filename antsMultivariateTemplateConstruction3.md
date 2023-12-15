#### Usage Instructions
Download/Copy the [script](scripts/antsMultivariateTemplateConstruction3.sh) to your `$ANTSPATH` and make it executable.

#### Call it like you would any bash script
`antsMultivariateTemplateConstruction3.sh -d 3 -X ${brain_mask} -Y ${roi_mask} -i 2 -A 2 -k 1 -f 6x4x2x1 -s 4x2x1x0vox -q 200x100x50x0 -t Affine -m MI -c 0 -r 1 -o MY_Affine_ sub*avg.nii.gz`