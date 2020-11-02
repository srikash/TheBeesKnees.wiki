# ITK-SNAP Segmentation I

### Segmenting for laminar analysis

1. Open upsampled anatomical image in ITK-SNAP `itksnap -g mp2rage_t1w.nii`

2. Segment every 4/5th slice of the ROI

![Every 4/5th axial slice here](https://github.com/srikash/TheBeesKnees/blob/main/imgs/itksnap_quickbits_1.png)

3. Click on Tools -> Interpolate labels

![Interpolate Labels option](https://github.com/srikash/TheBeesKnees/blob/main/imgs/itksnap_quickbits_2.png)

4. Interpolate along the axis of interest, in this case, Axial.

![And its done ...](https://github.com/srikash/TheBeesKnees/blob/main/imgs/itksnap_quickbits_3.png)

5. Voila! Say goodbye to [RSI](https://www.nhs.uk/conditions/repetitive-strain-injury-rsi/)!