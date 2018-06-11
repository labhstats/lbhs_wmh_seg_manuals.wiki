# UBO Detector:

* Article: https://www.sciencedirect.com/science/article/pii/S105381191830260X
* Homepage: https://cheba.unsw.edu.au/group/neuroimaging-pipeline
* Quick guide pdf: https://cheba.unsw.edu.au/sites/default/files/photo_gallery/Neuroimaging%20Group%20Pipeline%20Quick%20Start%20Manual.pdf
* Quick guide html: https://cheba.unsw.edu.au/content/quick-start-manual

## Pros and cons:
* More sensitive and correct.
* Time consuming without working "parfor" in MatLab, 0.5 hour per image.
* Require T1 and T2 FLAIR.

## Proclaimed speed:
* Flaunts an average time of 15min per image, Xeon 22 Core 2.20GHz.

## Data handling:
* Has a nice "WMH_spreadsheet.txt" file (i.e. csv/dataframe file) ensuring easy usage. 


## Issues and runs:

### Issue 1: Parallell Computing Toolbox not working properly (LOCAL error)
With specs: Debian 9, K420, MatLab R2017b, SPM12, CNS 2.0.1

#### Overkill Fix to Issue 1: (on Debian and possibly other systems)
1. Run the installer (same version as current build) with "sudo ./install" from terminal in install folder.
2. Select all available products for installation and let the installer overwrite everything.
3. Refresh (default) the "pathdef.m" file with respect to the clean install.
4. Add the necessary SPM12 paths and CNS paths.

### Partially successful run 1: (Affected by Issue 1)
With specs: Debian 9, K420, MatLab R2017b, SPM12, CNS 2.0.1
Ran sequentially for 2 subjects, standard settings, which took approx 1 hour.

###  run 2: