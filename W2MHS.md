# W2MHS segmentation algorithm:

Algorithm page: https://www.nitrc.org/projects/w2mhs/

## Pros and cons:
- Unorganized output, i.e. no effort made to rename output to something logical.
- Fast.
- Takes marginally less space than UBO.
- 

## Issues:

### Compiler issue: 
- Possible fix at https://www.nitrc.org/forum/forum.php?thread_id=9123&forum_id=3854 (to be inserted directly in the "installW2MHS.m" file).
- Make sure that MATLAB actually supports the C++ compiler on system... 
- Multiple instances of MATLAB may be required, that will create further "pathdef.m" issues and symbolic link problems. *Sigh...* 
- Only R2018a version currently supports the Debian Stretch compiler gcc 6.3.0 (as the package manager do not provide gcc 4.9.x or gcc 5.x.x or less...) Of course if you *can* and manage to install a new/parallell compiler without creating issues then great.

## Runs:

### Finished run "TESTRUN1": 4 lesion intense cases (as in the other algorithms)
Default settings.

Storage used from 370MB to 2370MB, an increase by approximately 6.4 times. (Without conserve diskspace option.)

Nothing were classified (Received no pmaps and only NaNs in txt files) due to some parameters..? https://www.nitrc.org/forum/forum.php?thread_id=5666&forum_id=3854

### Finished run "TESTRUN2": 4 lesion intense cases
Without preprocessing.
Apparently not possible to turn off..?

### run "TESTRUN3": 4 lesion intense cases



