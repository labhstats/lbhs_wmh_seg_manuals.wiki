Creation of "_NIFTI files to segment_" procedure:
https://github.com/labhstats/mri_sort_filter_convert

All of these algorithms are prone to missing WMHs close to GM because of a threshold to distinguish them from GM; since their intensities are roughly equal.

UNET page:
https://github.com/labhstats/lbhs_wmh_seg_manuals/wiki/U-NET-(MICCAI-2017-WMH-segmentation-challenge-winner)-%5BUsing%5D-%5BGood%5D

LPA page:
https://github.com/labhstats/lbhs_wmh_seg_manuals/wiki/LPA

UBO page: https://github.com/labhstats/lbhs_wmh_seg_manuals/wiki/UBO-Detector

Segmentation evaluation code from MICCAI 2017 WMH challenge repository:
- https://github.com/hjkuijf/wmhchallenge/blob/master/evaluation.py
