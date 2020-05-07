# Research on Auslan translation (focusing on HMM)
## Summary of Goh's paper
[Automatic Recognition of Auslan Finger-spelling using Hidden Markov Models](https://pdfs.semanticscholar.org/6a77/b2499ba7edadb59d273aba48efdeeae26fd7.pdf)
Goh's system is based on computer vision

### Feature set
The feature set devised for this project consists of two components, a set of geometric features and a motion descriptor based on optical flow
#### Geometric Features
Geometric features are extracted using image moments analysis and Eigen analysis of the binary hand regions.

Basically there are three categories: 
-   Area
-   Angle or Orientation
-   Major and Minor Axis Length of Bounding Ellipse

Features:
-   Left hand angle of orientation
-   Left hand area
-   Left hand major axis length
-   Left hand minor axis length
-   Right hand angle of orientation
-   Right hand area
-   Right hand major axis length
-   Right hand minor axis length

#### Motion descriptor
In order to represent motion, optical flow is used to extract motion information from the video sequence.

Features:
-   X-velocity optical flow histogram (bins for ranges -4 to 4)
-   Y-velocity optical flow histogram (bins for ranges -4 to 4)

### Hidden Markov Models
HMM is used for feature classification

### Some other notes...
Grammar Network was used to improve continuous recognition
Note that grammar can be used even just for spelling

## Summary of Vamplew and Adams' paper

## Summary of Grobel and Assan's paper

## Summary of Holden's paper (An animated Auslan tuition system)
Title: An animated Auslan tuition system
Note: I couldn't find the paper

## Summary of Holden's paper (Automatic Recognition of Colloquial Australian Sign Language)
[Automatic Recognition of Colloquial Australian Sign Language](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.132.8038&rep=rep1&type=pdf)
__NOTE__: This seems a little bit high level for now, shall keep this in view for further investigation in colloquial auslan is required.

### System Abstratction
Holden's system comprises three components
1.  tracking module that identifies the face and the hands while dealing with partial occlusions
2.  Feature extraction process that extracts features that are invariant to scale, 2D rotation and signing speed by using relative geometrical positioning and shapes of the target objects, as well as moving direction
3.  Recognition modules which uses HMMs combined with a grammar to recognise colloquial Auslan phrases

### Tracking module
_This part seems to be pose estimation's job, so probably don't have to worry about this for now..._

### Feature extraction
_This part may partly be pose estimation's job, but it informs us what could be the useful features._
The feature sets comprises positional relationship between the hands and the face, including the angles between them, the ratio of the areas as captured by the camera.

### Hidden Markov Models
HMM is used for feature classification
The HTK provides a number of default implementations of the algorithms needed to implement HMMs
_Note that the HTK is available for download with a license agreement from [here](http://htk.eng.cam.ac.uk/)_

## Main problem to investigate
-   What kind of feature should we use to train the system?

## Software
Some potential software that we can use to implement HMM:
- [HTK](http://htk.eng.cam.ac.uk/)
- [hmmlearn](https://github.com/hmmlearn/hmmlearn) (Notice that this is only for unsupervised learning)
- [pomegranate](https://github.com/jmschrei/pomegranate)