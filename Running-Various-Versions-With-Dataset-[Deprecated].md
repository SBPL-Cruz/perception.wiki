## Branch
roman_devel

## A. Dataset Preparation
1. Generate Dataset and ground truth from NDDS
2. Use convert script to convert to COCO dataset format. This will produce a .json file with images and corresponding ground truth information

## B. Setup
1. Create a python 3 virtual environment :
```
conda create --name perch
conda activate perch
```
2. Install dependencies in requirements file
 ```
 pip install pycocotools
 pip install pillow
 pip install scikit-image
 pip install git+git://github.com/waspinator/coco.git@2.1.0
 pip install git+git://github.com/waspinator/pycococreator.git@0.2.0
 pip install dipy
 pip install glumpy
 conda install pyopengl
 pip install scikit-build
 pip install rospkg
 pip install python-pcl
 pip install defusedxml
 pip install plyfile
 pip install sklearn
 pip install empy
 ```
3. Create a catkin_ws and clone the following (clone realsense package to work with real camera) into the src folder:
```
https://github.com/SBPL-Cruz/improved-mha-planner -b renamed
https://github.com/SBPL-Cruz/sbpl_utils.git -b renamed
https://github.com/IntelRealSense/realsense-ros
https://github.com/SBPL-Cruz/ros-keyboard
```
4. Clone ```roman_devel``` branch of this repo in the src folder of your catkin_ws:
```
git clone https://github.com/SBPL-Cruz/perception -b roman_devel
```
5. Install Open CV 2.4 if not already installed. You can follow steps on the <a href="https://docs.opencv.org/2.4/doc/tutorials/introduction/linux_install/linux_install.html">Open CV website</a>
6. Install gsl, vtk library etc.:
```
sudo apt-get install libgsl-dev libvtk6-dev libglew-dev libsdl2-dev
```
7. Create a workspace with Python 3 compatible versions of some ROS packages by following steps here - https://github.com/SBPL-Cruz/ros_python3_ws

## C. PERCH Configuration
### Running Depth Only
1. Check height and width of render camera used in utils/utils.h
2. Check params in config/pr2_planner_config.yaml and config/pr2_env_config.yaml : 
     * use_lazy should be true for multiple objects and faster runtimes
     * use_downsampling should be true for faster runtimes
3. Check that pr2_* yaml files are being used in tools/fat_dataset/perch.py
4. Check that kUseColorCost, kUseHistogramLazy are false in search_env.cpp
5. Inflation epsilon for depth only can be low (around 3-4) also

### Running RGBD
1. Check height and width of render camera used in utils/utils.h
2. Check params in config/pr2_planner_config.yaml and config/pr2_env_config.yaml : 
     * use_lazy should be true for multiple objects and faster runtimes
     * use_downsampling should be true for faster runtimes
3. Check that pr2_* yaml files are being used in tools/fat_dataset/perch.py
4. Check that kUseColorCost is true in search_env.cpp
5. Inflation epsilon for RGBD has to be high (around 10)

### Running 6D
1. Check that the model repo is cloned (https://github.com/SBPL-Cruz/maskrcnn-benchmark) and environment is setup according to https://github.com/SBPL-Cruz/maskrcnn-benchmark/blob/master/INSTALL.md
2. Check height and width of render camera used in utils/utils.h
3. Check params in config/pr3_planner_config.yaml and config/pr3_env_config.yaml : 
     * use_lazy should be true for multiple objects and faster runtimes
     * use_downsampling should be true for faster runtimes
4. Check that pr3_* yaml files are being used in tools/fat_dataset/perch.py
5. Check that kUseColorCost, kUseHistogramLazy are false in search_env.cpp
6. Inflation epsilon for RGBD has to be high (around 5)

## D. Running the Script
1. Once PERCH has been configured correctly, use the tools/fat_tools/fat_pose_image.py to run PERCH on the dataset
2. Copy run_sameshape() function and create one for your dataset
3. Change the following paths in perch.py and fat_pose_image.py to reflect correct paths on your system : 
     *