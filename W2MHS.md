# W2MHS segmentation algorithm:

Algorithm page: https://www.nitrc.org/projects/w2mhs/

## Issues:

### Compiler issue: 
- Possible fix at https://www.nitrc.org/forum/forum.php?thread_id=9123&forum_id=3854 (to be inserted directly in the "installW2MHS.m" file).
- Make sure that MATLAB actually supports the C++ compiler on system... 
- Multiple instances of MATLAB may be required, that will create further "pathdef.m" issues and symbolic link problems. *Sigh...* 
- Only R2018a version currently supports the Debian Stretch compiler gcc 6.3.0 (as the package manager do not provide gcc 4.9.x or gcc 5.x.x or less...) Of course if you *can* and manage to install a new/parallell compiler without creating issues then great.
