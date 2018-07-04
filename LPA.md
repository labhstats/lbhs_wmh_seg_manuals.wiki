
# Lesion Prediction Algorithm: (LPA)

* Homepage: https://www.applied-statistics.de/lst.html
* Main documentation and installation guides found at: https://www.applied-statistics.de/LST_documentation.pdf
* Download: https://www.applied-statistics.de/lst.html#LST_Download_content
* LPA implementation details (Section 6.1): http://nbn-resolving.de/urn:nbn:de:bvb:19-203731 or https://edoc.ub.uni-muenchen.de/20373/1/Schmidt_Paul.pdf 

## Pros and cons:

* Pro: Fast, easy to make work (read simple), require only T2_FLAIR and need "little" extra storage. The returned probability mask aligns with the original T2_FLAIR image.
* Con: Underestimates and no neat summarising reports in plain TEXT/CSV. Though this can be handled by an "extract" function in the LST toolbox.
* Have to re-estimate WMH volume outside of LST since they are apparently wrong??

## Data handling:
Requires only a T2_FLAIR image as input. Assume BIDS structure of images to simplify.
* Suppose the input file name is: "t2_flair_3d.nii" (Yes, require unzipped NIFTI);
* Then the output files are:
1. Lesion map: "ples_lpa_mt2_flair_3d.nii" (with values between 0-1);
2. and resliced original image that align with Lesion map: "mt2_flair.3d.nii". 

It looks like the Lesion map does align with the original image (checked 1), but this is not guaranteed I suppose?

The lesion maps are to be used as input in the post processing algorithms to extract the total lesion volume (TLV) and number of clusters (N/NoC), and create binary lesion maps.

## Issues and runs:
### Issue 1: 
With specs: @Debian 9, K420, LST 2.0.15, SPM12, MATLAB R2017b academic licence.
* The HTML report creation seems to be the greatest issue (causing segmentation violations), but is most likely only a Linux problem.
* Fix issue num. 1: Start MatLab with "matlab -softwareopengl", see https://se.mathworks.com/matlabcentral/answers/345994-matlab-crashes-when-creating-plots-in-linux other useful information if not Linux specific, https://se.mathworks.com/help/matlab/ref/opengl.html

### Successful run 1: 
With specs: @Debian 9, K420, LST 2.0.15, SPM12, MATLAB R2017b academic licence.
* No reference, HTML reports = Yes.
* Approx 100s per image, minus HTML reports which took approx 125s per report! 

It may be an idea to omit the HTML reports!

* Observed an increase in file space.

### Successful run 2:
With specs: @Debian 9, K420, LST 2.0.15, SPM12, MATLAB R2017b academic licence.
* No reference, HTML reports = No.
* Approx 100s per image still.

It was a good idea to omit the HTML reports.

* Observed data multiplication by 6 times, tops. (Ref: Our uncompressed T2_FLAIR files take up 23.1MB)
* Not a 100% confident the scaling is true.

### Successful run 3: (Without GUI)
With specs: @Debian 9, K420, LST 2.0.15, SPM12, MATLAB R2017b academic licence.
* Running sequentially still for our 2 test images.
* An increase in speed at approx 5-15sec per image! Effectively translating to approx 5-15% decrease in computation time! Which is huge for many images. (Although, the way it is implemented in the script may not be optimal and slight overhead could be unaccounted for.)

### Successful run 4: 4 cases with lots of WMH
With specs: @Debian 9, K420, LST 2.0.15, SPM12, MATLAB R2017b academic licence.

Appears to do well. Perhaps better than UBO per standard settings. Except for some spots that are in close to GM.

Storage increased from 185MB used to 717MB. This implies an increase in space used by 4 times; take into account that nothing further from a probability WMH map has been calculated in terms of progression; and no summarising csv either. 

