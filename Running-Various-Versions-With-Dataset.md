## Branch
roman_devel

## Dataset Preparation
1. Generate Dataset and ground truth from NDDS
2. Use convert script to convert to COCO dataset format

## Running Depth Only
1. Check height and width of render camera used in utils/utils.h
2. Check params in config/pr2_planner_config.yaml and config/pr2_env_config.yaml : 
 * use_lazy should be true for multiple objects and faster runtimes
 * use_downsampling should be true for faster runtimes
3. Check that pr2_* yaml files are being used in tools/fat_dataset/perch.py
4. Check that kUseColorCost, kUseHistogramLazy are false in search_env.cpp

## Running RGBD

## Running 6D

## Running on Robot/Bagfile