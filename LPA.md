
# Lesion Prediction Algorithm: (LPA)

* Homepage: https://www.applied-statistics.de/lst.html
* Main documentation and installation guides found at: https://www.applied-statistics.de/LST_documentation.pdf
* Download: https://www.applied-statistics.de/lst.html#LST_Download_content

## Data handling:
Requires only a T2_FLAIR image as input. Assume BIDS structure of images to simplify.
* Suppose the input file name is: "t2_flair_3d.nii" (Yes, require unzipped NIFTI);
* Then the output files are:
1. Lesion map: "ples_lpa_mt2_flair_3d.nii";
2. and resliced original image that align with Lesion map: "mt2_flair.3d.nii".

## Issues and runs:
### Issue 1: 
With specs: @Debian 9, K420, LST 2.0.15, SPM12, MATLAB R2017b academic licence.
* The HTML report creation seems to be the greatest issue (causing segmentation violations), but is most likely only a Linux problem.

### Successful run 1: 
With specs: @Debian 9, K420, LST 2.0.15, SPM12, MATLAB R2017b academic licence.
* Approx 100s per image, minus HTML reports which took approx 125s per report! 
* Fix issue num. 1: Start MatLab with "matlab -softwareopengl", see https://se.mathworks.com/matlabcentral/answers/345994-matlab-crashes-when-creating-plots-in-linux

It may be an idea to omit the HTML reports!

* Observed an increase in file space occupied by times 4, at least.

### Successful run 2:
With specs: @Debian 9, K420, LST 2.0.15, SPM12, MATLAB R2017b academic licence.
* Approx 
