# UBO Detector:

* Article: https://www.sciencedirect.com/science/article/pii/S105381191830260X
* Homepage: https://cheba.unsw.edu.au/group/neuroimaging-pipeline
* Quick guide pdf: https://cheba.unsw.edu.au/sites/default/files/photo_gallery/Neuroimaging%20Group%20Pipeline%20Quick%20Start%20Manual.pdf
* Quick guide html: https://cheba.unsw.edu.au/content/quick-start-manual

## Pros and cons:
* More sensitive and correct.
* Require T1 and T2 FLAIR.
* No apparent way to omit the QC..?
* Too detailed... or can produce too many unnecessary NIFTI files.
* Output is Gzipped, except some SPM12 computations/segments.
* Have to fix World Matrix.
* Have to re-estimate volume in FLAIRSPACE! (as it is only done in DARTEL??)

## Proclaimed speed:
* Flaunts an average time of 15min per image, Xeon 22 Core 2.20GHz.
* With (Xeon 6 cores 12 threads 3.60GHz) we managed 0.5hours for 2 images; which is almost similar on average; or double; depends on how it is defined I suppose?

## Data handling:
* Create required data structure with: https://github.com/labhracorgi/mri_sort_filter_convert/blob/master/other/ubo_cns_copyfier_workspace.py
* Has a nice "subjects/WMH_spreadsheet.txt" file (i.e. csv/dataframe file) ensuring easy usage further.
* Has a  "subjects/ID/mri/extractedWMH/ID_WMH_Flairspace.nii.gz" NIFTI file that can be overlaid old file without problem, i.e. not in DARTEL space.
* Has a "subjects/ID/stats/" folder with two text files that summarises Number of Clusters (NoC) ["ID_WMH_NoC.txt"] and volumes ["ID_WMH_vol.txt"]; supposedly ID specific. 


## Issues and runs:

### General CNS (and UBO detector) issue with Debian 9:
The FSL 5.0 package may not be installed "correctly" or how it has been in previous Debian and other Linux distros. As such some functions that opens files or tries to write locally may not function properly. A clear example that has been observed is FSLView (http://neuro.debian.net/pkgs/fslview.html), that for some reason just does not work.

### Recurrent MatLab/CNS warning:
_Warning: File: WMHextraction_preprocessing_Step4.m Line: 56 Column: 70_
_The temporary variable flowMap will be cleared at the beginning of each iteration of the parfor loop._
_Any value assigned to it before the loop will be lost.  If flowMap is used before it is assigned in the parfor loop, a runtime_
_error will occur._
_See Parallel for Loops in MATLAB, "Temporary Variables"._
*  _In UBO_Detector>WMHextraction_main_noQCstops (line 3178)_
*  _In UBO_Detector>extractWithoutStops_Callback (line 650)_
*  _In gui_mainfcn (line 95)_
*  _In UBO_Detector (line 42)_
*  _In matlab.graphics.internal.figfile.FigFile/read>@(hObject,eventdata)UBO_Detector('extractWithoutStops_Callback',hObject,eventdata,guidata(hObject))_


### Issue 1: Parallell Computing Toolbox not working properly (LOCAL error)
With specs: Debian 9, K420, MatLab R2017b, SPM12, CNS 2.0.1

#### Overkill Fix to Issue 1: (on Debian and possibly other systems)
1. Run the installer (same version as current build) with "sudo ./install" from terminal in install folder.
2. Select all available products for installation and let the installer overwrite everything.
3. Refresh (default) the "pathdef.m" file with respect to the clean install.
4. Add the necessary SPM12 paths and CNS paths.

### Issue 2:
Could be an issue with only selecting "Download" to check locally". Solution (to potential problem) is obvious.

### Issue 3: NOT FIXED
**The returned FLAIRSPACE WMH masks DO NOT align (world matrix) with the original T2_FLAIR IMAGE!** It is a slight difference from original T2 FLAIR image, but it has to be corrected by some software. Our proposing solution will be in the form of a MeVisLab script.

### Partially successful run 1: (Affected by Issue 1)
With specs: Debian 9, K420, MatLab R2017b, SPM12, CNS 2.0.1

Ran sequentially for 2 subjects, standard settings, which took approx 1 hour.

### Failed run 2: (Post Fix 1)
With specs: Debian 9, K420, MatLab R2017b, SPM12, CNS 2.0.1

An error occurred when only selecting "Download to check locally"..? A lot of system calls that did not go through. Ended at kNN since it couldn't find a tissue from the segmentation process.
Not clear what caused this, but a "semi" reset of the "pathdef.m" file were done just in case.

### Successful run 3: (Post Issue 2)
With specs: Debian 9, K420, MatLab R2017b, SPM12, CNS 2.0.1

Still getting "Parallel loop" warning signs. But it is clearly running in parallel based on the output.
* 0.5 hours elapsed for 2 images.
* Still 8 cores available throughout the process.

### Successful run 4: (Suppressing 3 QCs)
With specs: Debian 9, K420, MatLab R2017b, SPM12, CNS 2.0.1

Suppressed QC1, 2 and 3 in code. Did not find "final_native" script.
And only those remained suppressed, while the "final_native" popped up... Need to find that.
Suppressing "CNSP_webViewSlices_overlay" in the 3 QC matlab files completely removed QC, so instead try to suppress "web()" function in "CNSP_webViewSlices_overlay" itself for "display_online" option in UBO. (Since the web reports themselves can be of use later since they are neatly summarized.)

### Successful run 5: (Suppressing CNSP_webViewSlices_*.m web/archive)
With specs: Debian 9, K420, MatLab R2017b, SPM12, CNS 2.0.1

No web-viewers popped up and QCs are still produced for posteriority. Great.

### Successful run 6: 4 cases with large amounts of WMH
With specs: Debian 9, K420, MatLab R2017b, SPM12, CNS 2.0.1

Still 6-8 cores free. Time spent calculating was: 0.64 hours.

It seems like the algorithm is prioritising finishing segmentations before calculating other files and summaries. Which should be taken into consideration, but also should not have an effect on the result.

### Successful run 7: 4 cases with large amounts of WMH and reduced threshold to 0.05
With specs: Debian 9, K420, MatLab R2017b, SPM12, CNS 2.0.1

Time spent calculating was: 0.64 hours.

Discovered that the settings are not strictly "linear" or independent from each other. (i.e. the FLAIRSPACE MASK did not cover the same as 0.70 although it did cover more, apparently.)

4 subjects of 391MB -> 2700MB of space used. Approximately 7 times more space used.

### Finished run 8: 4 cases with large amounts of WMH and k set to 27 (3^3)
With specs: Debian 9, K420, MatLab R2017b, SPM12, CNS 2.0.1

Time spent calculating was: 0.58 hours.

7-8GB of RAM seems to have been used, which may because of the increase in k. Still sufficient space.

Visual inspection reveals that the performance seems to be overall worse... Although a relatively sized minority of voxels are improved.
