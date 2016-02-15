Ideas for OpenALPR Google Summer of Code 2016
===============================================

Project: Detection Proposals to Improve LPR Detection Speed
----------------------------------------------------------------

**Brief explanation**: OpenALPR uses a cascade detector (LBP) to find likely plate regions.  This is a computationally 
intensive process.  Various detection proposals such as Selective Search (described here: http://rodrigob.github.io/documents/2014_bmvc_selective_search_with_supplementary_material.pdf) may be used to limit the search domain and significantly improve performance.

**Expected results**: A library module that implements the feature along with training scripts and unit tests

**Knowledge Prerequisite**: Linux, C++, CMake

**Mentor**: Matt Hill


Project: Object Pose Estimation to Improve Edge Detection
----------------------------------------------------------------

**Brief explanation**: Object Pose Estimation is frequently used in facial recognition.  The technique also applies to license plate recognition for finding plate corners and text regions.  Using the DLib library (http://blog.dlib.net/2014/08/real-time-face-pose-estimation.html) it is possible to train a dataset to detect plate corners.

**Expected results**: A library module that implements the feature, trained data for US and European style plates, training scripts, and unit tests

**Knowledge Prerequisite**: Linux, C++, CMake

**Mentor**: Matt Hill



Project: Add Zoning to OpenALPR
--------------------------------------

**Brief explanation**: OpenALPR scans images using a cascade classifier.  Often, users know in advance which areas could possibly contain plates.  This feature involves implementing a filter to remove invalid regions so that they are not considered.  

**Expected results**: A simple GUI for configuring the valid regions, updated plate detection code to implement the feature.

**Knowledge Prerequisite**: Linux, C++, CMake, OpenCV

**Mentor**: Matt Hill


Project: Vehicle Detection
--------------------------------------

**Brief explanation**: OpenALPR does not detect vehicles in an image.  Instead it looks for license plates.  Adding a vehicle detector may improve accuracy and performance by 1.) Removing false positives, and 2.) Reducing the area that needs to be scanned for plates.

**Expected results**: A library module implementing the feature, trained data for vehicles, training scripts, and unit tests.

**Knowledge Prerequisite**: Linux, C++, CMake

**Mentor**: Matt Hill



Project: State license Plate Detection using a Convolutional Neural Network
------------------------------------------------------------------------------

**Brief explanation**: Differentiating between different license plate issuers (e.g., Maryland versus California) is possibly by training a convolutional neural network.  This feature would automatically differentiate between plates from different sources such as the USA and Europe.

**Expected results**: A library module implementing the feature, trained data for US and Europe, training scripts, and unit tests

**Knowledge Prerequisite**: Linux, C++, CMake, Convolutional Neural Networks

**Mentor**: Matt Hill


Project: Realtime Object Tracking
-------------------------------------------

**Brief explanation**: OpenALPR considers each frame as an independent input.  Each frame is scanned with LBP, which is an expensive operation.  This feature would track license plates as they move from frame to frame.  Rather than scanning with LBP each time, the object tracking would track the license plate and perform a full scan less frequently.  http://blog.dlib.net/2015/02/dlib-1813-released.html

**Expected results**: Code integrated into OpenALPR that implements the feature.  Unit tests.

**Knowledge Prerequisite**: Linux, C++, CMake

**Mentor**: Matt Hill


Project: Alternative Methods for Plate Localization
-------------------------------------------------------

**Brief explanation**: Currently, we are using a cascade detector for plate localization.  Other approaches may be faster or more accurate.  HOG and MSER detectors are two possibilities.

**Expected results**: Research report and code comparing multiple approaches for LPR.  The best method(s) would be implemented into OpenALPR as a new detector module.

**Knowledge Prerequisite**: Linux, C++, CMake

**Mentor**: Matt Hill


Project: Improve Plate Edge Detection
-------------------------------------------------------

**Brief explanation**: OpenALPR uses Hough lines to detect plate edges.  Newer approaches with Neural Networks may be better suited to this type of segmentation.  

**Expected results**: Module using Caffe that detects plate edges given an input image.  

**Knowledge Prerequisite**: Linux, C++, CMake, Neural Networks

**Mentor**: Matt Hill



Project: Improve segmentation accuracy
-------------------------------------------------------

**Brief explanation**: The character segmentation algorithm uses vertical histograms to find breaks between characters.  Alternative methods using other AI algorithms may be more effective.

**Expected results**: Benchmark utility to show performance gain.  Replace segmentation code with newer algorithm.

**Knowledge Prerequisite**: Linux, C++, CMake

**Mentor**: Matt Hill	


Project: Neural network for character identification
-------------------------------------------------------

**Brief explanation**: Currently OpenALPR uses Tesseract for OCR.  Neural network classifiers (e.g., MNIST) may be more effective.

**Expected results**: Trained data and report for USA and Europe showing performance difference for various neural network models.

**Knowledge Prerequisite**: Linux, C++, CMake

**Mentor**: Matt Hill



Project: Reduce detection false positives
-------------------------------------------------------

**Brief explanation**: Image regions with strong vertical lines (e.g., Fences and vehicle grills) tend to cause false positives.  This project will train a CNN classifier to classify plate versus non-plate with high-speed and accuracy.

**Expected results**:

**Knowledge Prerequisite**: Linux, C++, CMake, Neural Networks

**Mentor**: Matt Hill





  