Welcome to the -Edge_Detection_to_QtGraphics_with_Approximate_Dimensions wiki!
Project Overview: This application captures live video from a webcam, allows users to freeze a frame with the Q key, and processes it to detect polygonal or curved object outlines, displaying them with their real-world dimensions (in cm) using Qt’s QGraphicsScene.

Technologies Used:

Qt 6 (C++/Widgets) for UI, graphics display
OpenCV 4.11.0 for Camera, image processing, shape detection QGraphicsView/Scene for Custom rendering of object outlines
Canny Edge Detection + Contours for Outline extraction
cv::minAreaRect+fitEllipse` for Real-world dimension estimation

Procedure Followed:

Downloaded OpenCV 4.11.0 Source and Contribution Files
Source File: https://opencv.org/releases/
Contribution File: https://github.com/opencv/opencv_contrib/tree/4.11.0 (for extra modules).

Created a OpenCV Directory with Open CV Files mentioned above and a Build Folder along with it

Via CMake GUI Add Source File as the OpenCV Source File and the Build it into the Build Folder. Configure it.

Once Configure is completed, made the following changes:
MAKE_BUILD_TYPE=Release

MAKE_INSTALL_PREFIX=C:/opencv-build/install

MAKE_C_COMPILER=C:/Qt/Tools/mingw1310_64/bin/gcc.exe

MAKE_CXX_COMPILER=C:/Qt/Tools/mingw1310_64/bin/g++.exe

BUILD_SHARED_LIBS=ON

BUILD_TESTS=OFF

BUILD_PERF_TESTS=OFF

BUILD_EXAMPLES=OFF

OPENCV_EXTRA_MODULES_PATH=C:/opencv-build/opencv_contrib/modules
Start Generating.

Once Generated, Install the mingw32 make.

Add the mingw bin file to the System Path.

Verify Every OpenCV DLL File to be present.

In a QMake Project on QT Creator, ensure to add the library and library dll.a in the .pro fle and continue with the code.

Include all the Required and Neccessary OpenCV and QTGraphics header files in Header and Source Files.

Create a Graphics View Item of a bigger dimension to incorporate the Camera View.

Compile and Run the Code Given in the Repository.

Calibration Method: To convert pixels to real-world dimensions, a manual calibration method is used. A ruler measuring 16 cm in length and 2.5 cm in height is placed flat below the camera (which is 40 cm above the surface). By detecting the ruler's pixel width (~203 px), we estimate the scale as cmPerPixel = 0.0734. This value is then used to convert all detected bounding box sizes into centimeters. To improve accuracy, especially for wide objects like the ruler, a small correction of +3.2 cm is added when width is much larger than height. You can recalibrate for your setup by placing an object of known size in view, capturing its detected pixel size, and recalculating cmPerPixel = actual_cm / pixel_width. Update this value in mainwindow.cpp and rebuild the project. For best results, ensure the reference object is flat, well-lit, and not tilted.

How to Use:

Launch the app from Qt Creator or your compiled binary.
The live camera feed will be displayed.
   3. Press Q to:

Capture the current frame

Detect object outlines

Display their shapes in the graphics view

Show dimension labels in centimeters

Automatically prompt to save the outline as an image

After pressing Q, you'll be prompted to save the scene as a .png file — this includes the outlines and labels exactly as shown in the GUI.