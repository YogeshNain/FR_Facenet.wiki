# Deep Learning based face recognition engine
  This repository uses facenet for face recognition. [Facenet paper](https://arxiv.org/abs/1503.03832) uses CNN for face
  recognition. Facenet implementation is take from [David](https://github.com/davidsandberg/facenet/) repository. He have done really great work. Face detection is done using [MTCNN](https://kpzhang93.github.io/MTCNN_face_detection_alignment/paper/spl.pdf) no alignment is done for recognition and feature extraction.
# Dependency 
- Tensorflow or Tensorflow gpu
- OpenCV
- Numpy
- Python

# Pre - Trained Model
- [Inception ResNet v1](https://drive.google.com/open?id=1R77HmFADxe87GmoLwzfgMu_HY0IhcyBz)

# Test Environment 
- Windows 10
- Linux (Ubuntu) 18
# Performance
On i7 processor with 8 GB RAM it is giving 8 FPS
# Usage
To run the project
- Make a folder name **[id]** in same dir as runFR.py is in. Now put photos in that in separate folder with name like
> --ID
> ----ID\Nain\Photo1.jpg
> ----ID\Nain\Photo2.jpg
> ----ID\ABC\Photo1.jpg
> ----ID\ABC\Photo2.jpg

Now Run 
```pyhton runFR.py -i [input video or stream url] -o [output video name no ext required] --scale <0.3 to 1.0>```

# Coming Soon
- Flask implementation of this module.
- Dashboard for adding and training FR module.
