# Links:
## Article:
- https://www.sciencedirect.com/science/article/pii/S1053811918305974?via%3Dihub

## Websites:
- https://github.com/hongweilibran/wmh_ibbmTum (GitHub)
- http://wmh.isi.uu.nl/wp-content/uploads/2017/09/sysu_media.pdf
- http://wmh.isi.uu.nl/results/
- http://wmh.isi.uu.nl/data/
- https://arxiv.org/pdf/1802.05203.pdf (old article)

# Comments:

## Run time:
For our current setup (as specified elsewhere in this Git) the run time was on average less than reported (50-60s).

## Model weights/HDF5 (.h5) data format:
Since the data was in this format it was sufficient to simply load the first part of the weights. The weights are found at their Git in the form of 3 parts of 300MB downloadable from Google Drive.

## Padding and cropping (Pre/post processing):
It was necessary to specify extra padding in my case. This was trivial enough to do using https://docs.scipy.org/doc/numpy-1.15.0/reference/generated/numpy.pad.html and array operators in Python. Remember to de-pad afterwards. Make sure that the pre- and post processing actually does what you want it to do; all the printing commands should be helpful for this purpose.

## Paths to images and saving of "relevant" images:
These would most likely have to be re-stated relatively to your system.
The following structure is recommended:
* Study folder.
* Data & Other folder.
* Data folder contains IDs.
* Other folder is used for outputting necessary and ancillary (.txt) files.
* ID folders contain image series folder (T1_3D_SAG & T2_FLAIR_3D).
* WM mask (derived from FreeSurfer) should lie under T2_FLAIR_3D folder.

If this is followed a path could look like "/home/user/.../current_run/data/", "/home/user/.../current_run/other/", "/home/user/.../current_run/data/\*IDs\*/T2_FLAIR_3D/wm_mask.nii.gz" and "/home/user/.../current_run/data/other/processed_IDs.txt". (... is just a wildcard directory path to "current_run" folder.)

Non-unix (Windows) users are urged to make sure that the paths are all valid.

## Constants:
Some constants were empirically set by the OG author. It is not necessarily clear if they are all changeable and what effects these may have.

### Thresholds for brain masks:
Thresholds, reportedly, for masking brains in the T1 and FLAIR during pre-processing was originally specified empirically as "thresh_FLAIR = 70" and "thresh_T1 = 30".

### Default number of (axial slice) columns and rows:
The default number of columns and rows required by the U-net is (200x200). These cannot(?) be changed and still expect the model to be working, since the algorithm weights have been trained at this resolution. If, however, the algorithm is to be trained on new data, these rows and columns should be changed.

### Stack of T1 and/or FLAIR images:
Constants named "flair" and "t1" are originally set to "true" which sums to 2 and determines the shape of input data. These can supposedly be changed to determine another input structure.

### Bayes Decision theory selection threshold:
The threshold 0.5 is used to binarize WMH maps, which adheres to standard theory. It is easily changed without affecting the core algorithm.

### Smoothing:
A smoothing parameter was originally set to 1.

## Additional information about our "hack":
### Differences:
* FSL BaSh calls to enforce FLAIR-space in the binary WMH maps.
* Recollection of processed IDs.
* Option to redo all IDs or continue [flag = "cont"] (skips those with binary WMH map).
* Diagnostics of cropping to input size. 
* FSL BaSh calls to mask the binary WMH maps in FLAIR-space with a White Matter mask. (This is triggered by flag = true.)

### Poorly handled cropping:
The way we handle cropping is not at all ideal, because these additional cropping/padding procedures are hard-coded.