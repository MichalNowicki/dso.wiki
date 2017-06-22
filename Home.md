Changes made to dso:

1. dso/scripts/dsoRun.py -> script that runs dso based on data stored in /mnt/data/Datasets/dso. You can set additional parameters:
xx detectionType 
- 0 -> original, 
- 1-> FAST on whole image with diff thresholds, 
- 2 -> ORBSLAM detection on undistorted image, 
- 3 -> ORBSLAM detection on undistorted image after equalize histogram was called
- 4 -> ORBSLAM detection but on originally undistorted image without photometric calibration
xx detectionTypeFastThreshold - values used as a threshold in FAST detection (detectionType = 1)
The scripts saves data in dso/build/bin/results/det_X_Y/sequence_NO_RUNID.txt, where:
* X is the detectionType
* Y is the detectionTypeFastThreshold or the minThreshold for ORBSLAM detection
* NO is the sequence number
* RUNID is the index of the run with the same parameters (starts with 0)