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
For our current setup (as specified elsewhere in this Git) the run time was on average less than reported; as expected (50-60s).

## HDF5 (.h5) data format:
Since the data was in this format it was sufficient to simply load the first part of the weights; found at their Git in the form as 3 parts of 300MB downloadable from Google Drive.

## Padding and cropping (Pre/post processing):
It was necessary to specify extra padding, in my case, but that was simple enough to do. Remember to de-pad afterwards. Make sure that the pre- and post processing actually does what you want it to do.

## Paths to images and saving of "relevant" images:
These would most likely have to be re-stated relatively to your system.

## Constants:
Some constants are set. For instance mask thresholding during pre-processing and "default" number of columns and rows required by the U-net. The latter cannot be changed and still expect the model to be working.

## Bayes Decision theory selection threshold:
The threshold 0.5 is used to binarize WMH maps, which obviously adheres to standard theory, but is still easily changed.