The programs (LPA and UBO) do by themselves calculate WMH volume and NoC.

But, closer inspection using MeVisLab (CalculateVolume) and FSL (fslstats and fslmaths) they have shown to be wrong.

Errors may occur due to:
- Estimation in a different space; that is the solution for the UBO detector at least.
- The same **may** be said about LPA, but it is not clear WHY as there are not really any transformations involved.