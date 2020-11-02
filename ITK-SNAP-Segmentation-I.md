# ITK-SNAP Segmentation I

### Segmenting for laminar analysis

1. Open upsampled anatomical image in ITK-SNAP `itksnap -g mp2rage_t1w.nii`

2. Segment every 4/5th slice of the ROI

3. Click on Tools -> Interpolate labels

4. Interpolate along the axis of interest, in this case, Axial.

5. Voila! ITK-SNAP saves the day.