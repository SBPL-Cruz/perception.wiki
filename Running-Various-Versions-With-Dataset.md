## Branch
roman_devel

## Dataset Preparation
1. Generate Dataset and ground truth from NDDS
2. Use convert script to convert to COCO dataset format. This will produce a .json file with images and corresponding ground truth information

## PERCH Configuration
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

## Running the Script
1. Once PERCH has been configured correctly, use the tools/fat_tools/fat_pose_image.py to run PERCH on the dataset