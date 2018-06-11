# UBO Detector:

* Article: https://www.sciencedirect.com/science/article/pii/S105381191830260X
* Homepage: https://cheba.unsw.edu.au/group/neuroimaging-pipeline
* Quick guide pdf: https://cheba.unsw.edu.au/sites/default/files/photo_gallery/Neuroimaging%20Group%20Pipeline%20Quick%20Start%20Manual.pdf
* Quick guide html: https://cheba.unsw.edu.au/content/quick-start-manual

## Pros and cons:
* More sensitive and correct.
* Time consuming without working "parfor" in MatLab, 0.5 hour per image.
* Require T1 and T2 FLAIR.

## Data handling:

## Issues and runs:

### Issue 1: Parallell Computing Toolbox
With specs: Debian 9, K420, MatLab R2017b, SPM12, CNS 2.0.1
No idea yet how to fix, but it runs sequentially. Which is too slow for 1800 subjects.

### Partially successful run 1:
With specs: Debian 9, K420, MatLab R2017b, SPM12, CNS 2.0.1
Ran sequentially for 2 subjects, which took approx 1 hour.