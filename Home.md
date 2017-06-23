Changes made to dso:

dso/scripts/dsoRun.py -> script that runs dso based on data stored in /mnt/data/Datasets/dso. You can set additional parameters:
* detectionType:

a) 0 -> original, 

b) 1-> FAST on whole image with diff thresholds,

c) 2 -> ORBSLAM detection on undistorted image, 

d) 3 -> ORBSLAM detection on undistorted image after equalize histogram was called

e) 4 -> ORBSLAM detection but on originally undistorted image without photometric calibration

f) 5 -> ORBSLAM detection with Shi-Tomasi on originally undistorted image without photometric calibration

g) 6 - > ORBSLAM detection with Harris Corner on originally undistorted image without photometric calibration

* detectionTypeFastThreshold - values used as a threshold in FAST detection (detectionType = 1)


The scripts saves data in dso/build/bin/results/det_X_Y/sequence_NO_RUNID.txt, where:
* X is the detectionType
* Y is the detectionTypeFastThreshold or the minThreshold for ORBSLAM detection
* NO is the sequence number
* RUNID is the index of the run with the same parameters (starts with 0)