### Topics
* OpenCV or image processing libraries
* QT or GUI framework

### OpenCV or image processing libraries
* **introduction**

  Here I will introduce two image processing libraries:

  * OpenCV:

    OpenCV (Open Source Computer Vision Library) is an open source computer vision and machine learning software library. OpenCV was built to provide a common infrastructure for computer vision applications and to accelerate the use of machine perception in the commercial products.

    The library has more than 2500 optimized algorithms, which includes a comprehensive set of both classic and state-of-the-art computer vision and machine learning algorithms. These algorithms can be used to detect and recognize faces, produce 3D point clouds from stereo cameras, find similar images from an image database, remove red eyes from images taken using flash, recognize scenery and establish markers to overlay it with augmented reality, etc. 

    It has C++, C, Python, Java and MATLAB interfaces and supports Windows, Linux, Android and Mac OS. OpenCV leans mostly towards real-time vision applications and takes advantage of MMX and SSE instructions when available. A full-featured CUDA and OpenCL interfaces are being actively developed right now.OpenCV is written natively in C++ and has a templated interface that works seamlessly with STL containers.

  * VLfeat:
    
    VLfeat is an open source library I used in my special topic on implementation course(實作專題) when I need to extract sift descriptor. I think its function is similar to openCV.

    The VLFeat open source library implements popular computer vision algorithms specializing in image understanding and local features extraction and matching. Algorithms include Fisher Vector, VLAD, SIFT, MSER, k-means, hierarchical k-means, agglomerative information bottleneck, SLIC superpixels, quick shift superpixels, large scale SVM training, and many others. It is written in C for efficiency and compatibility, with interfaces in MATLAB for ease of use, and detailed documentation throughout. It supports Windows, Mac OS X, and Linux. The latest version of VLFeat is 0.9.20.

    According to my personal experience, VLfeat is quite easy to use with clear documentation so that you can know the usage of every function easily. Its k-means and fisher vector encoding functions are awesome!!

* **Related to our lab**

  In this lab, we will use OpenCV library to perform a few techniques used in computer vision such as line/edge and round object detection. Moreover, in final project, we will need to use OpenCV to process images.

* **Question for the topics or our lab**

 No question about this topic now!

### QT or GUI framework
* **introduction**

  Qt is a cross-platform application framework that is widely used for developing application software that can be run on various software and hardware platforms with little or no change in the underlying codebase, while still being a native application with the capabilities and speed thereof. Qt is currently being developed both by the Qt Company, a subsidiary of Digia, and the Qt Project under open-source governance, involving individual developers and firms working to advance Qt. 

  Qt uses standard C++ with extensions including signals and slots that simplifies handling of events, and this helps in development of both GUI and server applications which receive their own set of event information and should process them accordingly. Qt supports many compilers, including the GCC C++ compiler and the Visual Studio suite. Qt also provides Qt Quick, that includes a declarative scripting language called QML that allows using JavaScript to provide the logic. With Qt Quick, rapid application development for mobile devices became possible, although logic can be written with native code as well to achieve the best possible performance. Qt can be used in several other programming languages via language bindings. It runs on the major desktop platforms and some of the mobile platforms. 

* **Related to our lab**

  In this lab, we will use Qt as our graphical user interface to perform openCV functions.

* **Question for the topics or our lab**

 No question about this topic now!
