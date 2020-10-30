## Prerequisites
1. Python 3 ([Anaconda](https://docs.anaconda.com/anaconda/install/linux/))
2. VS Code `sudo snap install code --classic`
3. YAML support for VS Code `code --install-extension redhat.vscode-yaml, code --install-extension docsmsft.docs-yaml`
4. dcm2niix ([rordenlab](https://github.com/rordenlab/dcm2niix/releases))

## Install using Pip
1. Create a conda virtual environment `conda create --name bidscoin python=3.7`

2. Activate the virtual environment: `conda activate bidscoin`

3. Install BIDScoin `pip install bidscoin`

## User Guide

### The fantastic four
1. _**dicomsort.py**_ Sorts and/or renames DICOMs in my_dicomsfolder into sub-directories my_dicomsfolder/SeriesNumber-SeriesDescription  
2. _**bidsmapper.py**_ Creates a bidsmap.yaml YAML file in my_bidsfolder/code/bidscoin  
3. _**bidseditor.py**_ Launches a GUI for looking at and small manual tweaking of the bidsmap.yaml  
4. _**bidscoiner.py**_ Converts bidsmap into BIDS NIfTIs  

### Steps

#### Prepare
1. DICOMs from the study are to be in folders, e.g. sub-01 , …. If not, do so. These sub-0* folders are in the parent (study-level) directory, e.g. _my_dicomsfolder_
2. Activate conda environment `conda activate bidscoin`

#### BIDScoin workflow
**Step-1: Sort DICOMs**  

Run `dicomsort.py my_dicomsfolder/sub-01`

Sorts DICOMs into sub-directories with SeriesNumber-SeriesDescription created: _my_dicomsfolder/sub-01/001-_ , _my_dicomsfolder/sub-01/002-_ , etc..

**Step-2: Make a BIDSmap**  

Run `bidsmapper.py ./my_dicomsfolder ./my_bidsfolder`

Makes a BIDsmap and launches the _bidseditor.py_ GUI that shows recognised (green) and unrecognised (red) data-modalities.  
A _bidsmap.yaml_ file is created in _my_bidsfolder/code/bidscoin/_.

_**N.B. for (thus far) BIDS incompatible sequences (MP2RAGE , ASL , VASO , even 3D-EPI)**_
1. Manually assign the scan category in the _bidseditor.py_ GUI as _anat_, _func_, _fmap_, etc..  
![](https://github.com/srikash/TheBeesKnees/blob/main/imgs/bidseditor_main-2.png)  
*Click EDIT to manually assign the modality category (adapted from [bidseditor_main.png](https://github.com/Donders-Institute/bidscoin/blob/master/docs/_static/bidseditor_main.png))*  
![](https://github.com/srikash/TheBeesKnees/blob/main/imgs/bidseditor_edit.png)  
*Select the required modality classification from the dropdown menu and click OK (adapted from [bidseditor_edit.png](https://github.com/Donders-Institute/bidscoin/blob/master/docs/_static/bidseditor_edit.png))*    
2. Save the _bidsmap.yaml_ and close the GUI.
3. The other fields can be modified in the bidsmap.yaml file using VScode. 
4. The naming scheme can be modified for each sequence a.k.a. provenance.  
5. Modify the labels under **_bids:_** such as _acq:_ , _mod:_ etc. or removing labels and replacing them with empty quotes (" ").  
6. Open BIDSeditor and check the changes `bidseditor.py ./my_bidsfolder`  

Tip from [Alex](https://github.com/alexanderkroner)  
"_Make sure to select the suffix that best describes the data from the dropdown menu or in the YAML file. Important if one plans to use fMRIPrep down the line._"

Check the _my_bidsfolder/code/bidscoin/bidsmap.yaml_ file for the following and change if necessary:  
![](https://github.com/srikash/TheBeesKnees/blob/main/imgs/addpath1.png)  
*This needs to be changed to the output of `whereis dcm2niix`*   

![](https://github.com/srikash/TheBeesKnees/blob/main/imgs/addpath2.png)  
*Example*  

![](https://github.com/srikash/TheBeesKnees/blob/main/imgs/addpath3.png)  
*Change ''-b' to ''-ba' for BIDS sidecar with anonymisation*     

**Step-3: BIDScoin-ing**  

Run `bidscoiner.py ./my_dicomsfolder/ ./my_bidsfolder/`

**Step-4: BIDS validation**  

After successful _coinage_, validate using bids-validator [online](https://bids-standard.github.io/bids-validator/) or [locally](https://github.com/bids-standard/bids-validator). 

## BIDS (in)compatibility

Exact specs for (thus far) BIDS incompatible sequences are still unclear, however, some [extension proposals](https://bids.neuroimaging.io/get_involved.html) are available.  
 
See here for : [MP2RAGE](https://github.com/bids-standard/bep001) , [ASL](https://bids.neuroimaging.io/bep005) , [SWI](https://bids.neuroimaging.io/bep004) , [pre-processing derivatives (anatomy)](https://bids.neuroimaging.io/bep011) , [pre-processing derivatives (functional)](https://bids.neuroimaging.io/bep012) , [pre-processing derivatives (resting-state)](https://bids.neuroimaging.io/bep013) etc..

## Full Credit to BIDScoin team at the Donders Insitute

Find them here: [BIDScoin Github](https://github.com/Donders-Institute/bidscoin)