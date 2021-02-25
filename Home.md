# **PYTHON ANNOTATION TOOL**
# **USER GUIDE**
## **ANNOTATION tOOL v125**

***
## **INTRODUCTION**

This guide presents the features and working of the annotation tool created by Erik Altermann for the DFG project on Human Activity Recognition (HAR) for Transfer Learning conducted at the Innovation lab of Technical University Dortmund, as a collaborative project between the Logistics and Pattern Recognition Department.
The annotation tool is intended to ease the process of window selection, class and attribute selection, during the annotation and revision process. Using this tool, one can load unlabelled “.cvs” files obtained from a motion capture (MoCap) system and play the video data contained in them. This further facilitates the annotator to split the frames based on the action sequences, playing the video forward and backward with varying speed, setting classes and attributes for intervals/windows in the video, merge/split frames, attaining neural network annotation predictions for further revision, etc.
The tool and the manual are prone to further modifications based on further research. For further updates, please follow:

Related paper:[https://www.mdpi.com/1424-8220/20/15/4083](https://www.mdpi.com/1424-8220/20/15/4083)

Tool: [https://github.com/wilfer9008/Annotation_Tool_LARa](https://github.com/wilfer9008/Annotation_Tool_LARa)

Guide: [https://github.com/nilahnair/DFG-Project](https://github.com/nilahnair/DFG-Project)

## **SOFTWARE REQUIREMENTS**

This application is based on Python version 3.7 or new. The following libraries are further required for the tool's usage.

* pyqt5 
* pyqtgraph 
* pyopengl 
* scipy 
* pytorch 
* scikit-learn 
* numpy 
* dill

Note: For first time users of Python and the toolset, a tutorial for installing Python is given here: [https://github.com/nilahnair/DFG-Project/blob/main/Annotation%20Tool%20Installation%20Tutorial.docx](https://github.com/nilahnair/DFG-Project/blob/main/Annotation%20Tool%20Installation%20Tutorial.docx)

## **TOOL FEATURES**


