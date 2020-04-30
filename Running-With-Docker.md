## Building Image
```
https://github.com/SBPL-Cruz/perception
cd docker
docker build -t perch . 
```

## Using Image
1. Install Docker using the steps [here](https://github.com/fmidev/smartmet-server/wiki/Setting-up-Docker-and-Docker-Compose-(Ubuntu-16.04-and-18.04.1)) for Ubuntu 16.04
1. Install Nvidia-Docker toolkit for GPU access. Follow steps [here](https://github.com/NVIDIA/nvidia-docker/) (for Docker version > 19) or [here](https://github.com/NVIDIA/nvidia-docker/wiki/Installation-(version-2.0)) (for Docker version < 19) depending on your Docker version.

2. If you are editing the code, use the **debug** version of docker image: 
 * Pull the latest image 
  ```
  docker pull thecatalyst25/perch_debug:3.0
  ```
 * Clone this repo which contains the code locally (skip this step if you already have it cloned) : 
  ```
  git clone https://github.com/SBPL-Cruz/perception
  ```
 * Run docker by mounting the code to ws : 
 ```
 docker run --runtime nvidia \
           -it --net=host \
            -v {local path to directory containing trained model}:/data/models \
            -v {local path to directory containing YCB_Video_Dataset}:/data/YCB_Video_Dataset \
            -v {local path to directory for storing perch output}:/data/perch_output \
            -v {local path to directory for storing model output}:/data/model_outputs
            -v {local path to cloned "perception" repo}:/ros_python3_ws/src/perception perch_debug:latest 
 ```
**Depending on your Nvidia toolkit you may have to use ```--gpus all``` instead of ```--runtime nvidia```**
* Build the workspace (from inside the Docker shell) : 
```
source /opt/ros/kinetic/setup.bash
cd ros_python3_ws/
catkin init
catkin config -DPYTHON_EXECUTABLE=/miniconda/envs/py36/bin/python -DPYTHON_INCLUDE_DIR=/miniconda/envs/py36/include  -DPYTHON_LIBRARY=/miniconda/envs/py36/lib/libpython3.6m.so
catkin build sbpl_perception
```
* Run the code : 
```
roscore&
source /ros_python3_ws/devel/setup.bash 
Xvfb :5 -screen 0 800x600x24 & export DISPLAY=:5;
cd /ros_python3_ws/src/perception/sbpl_perception/src/scripts/tools/fat_dataset
python fat_pose_image.py --config config_docker.yaml
```
* For running on robot : 
```
export ROS_MASTER_URI=http://192.168.11.123:11311
export ROS_IP='192.168.11.23'
source /ros_python3_ws/devel/setup.bash 
Xvfb :5 -screen 0 800x600x24 & export DISPLAY=:5;
roslaunch object_recognition_node walker_object_recognition_robot.launch 

```
3. For using the **release** version : 
 * Pull the latest image 
  ```
  docker pull thecatalyst25/perch
  ```
 * Run it using this command (please note that the correct directories for dataset, models and storing outputs need to be mounted as below using the ```--v``` option). Please node that you need to have roscore running on your machine for this to work : 
  ```
docker run --runtime nvidia \
           -it --net=host \
            -v {local path to directory containing trained model}:/data/models \
            -v {local path to directory containing YCB_Video_Dataset}:/data/YCB_Video_Dataset \
            -v {local path to directory for storing perch output}:/data/perch_output \
            -v {local path to directory for storing model output}:/data/model_outputs perch:latest 
  ```
**Depending on your Nvidia toolkit you may have to use ```--gpus all``` instead of ```--runtime nvidia```**

4. To visualize the poses in RVIZ, make sure ```roscore``` is running outside the docker and ```rviz``` is launched with the ```perception/sbpl_perception/src/scripts/tools/fat_dataset/rviz.rviz``` config file opened. To let RVIZ get the models for pose markers, make a symbolic link outside docker like so : 
```
ln -s /media/aditya/A69AFABA9AFA85D9/Datasets/YCB_Video_Dataset /data
```
## Using debug image with workspace outside
This is useful for singularity since no write permissions inside the image :

1. Build singularity image from the docker image : 
```
singularity build  --fix-perms $SCRATCH/perch_debug.simg docker://thecatalyst25/perch_debug:3.0
```
2. Clone packages into workspace outside : 
```
git clone https://github.com/SBPL-Cruz/ros_python3_ws
cd ros_python3_ws/src
git clone https://github.com/SBPL-Cruz/improved-mha-planner -b renamed
git clone https://github.com/SBPL-Cruz/sbpl_utils.git -b renamed
git clone https://github.com/SBPL-Cruz/perception -b gpu_icp_ycb
```
2. Enter debug image shell after mounting above dir and go the folder. 
```
singularity shell --nv -B /pylon5/ir5fq3p/likhache/aditya/datasets/SameShape/:/data/SameShape -B /pylon5/ir5fq3p/likhache/aditya/datasets/roman/:/data/roman  -B /pylon5/ir5fq3p/likhache/aditya/datasets/YCB_Video_Dataset:/data/YCB_Video_Dataset -B /pylon5/ir5fq3p/likhache/aditya/fb_mask_rcnn/maskrcnn-benchmark/trained_models:/data/models -B /pylon5/ir5fq3p/likhache/aditya/perch/perch_output:/data/perch_output -B /pylon5/ir5fq3p/likhache/aditya/perch/model_output:/data/model_outputs -B /pylon5/ir5fq3p/likhache/aditya/perch/ros_python3_ws:/data/ros_ws -B /pylon5/ir5fq3p/likhache/aditya/perch/ros_python3_ws/src/perception/sbpl_perception/src/scripts/tools/fat_dataset/temp:/local $SCRATCH/perch_debug.simg
cd /data/ros_ws/
```
3. Run (to build workspace, since workspace is outside it doesn't need to rebuilt everytime container is started) : 
```
export CPLUS_INCLUDE_PATH=/usr/include/python3.6m/:$CPLUS_INCLUDE_PATH
source /opt/ros/kinetic/setup.bash
catkin init
catkin build sbpl_perception
```
4. Run code : 
```
source /opt/ros/kinetic/setup.bash
roscore&
source /data/ros_ws/devel/setup.bash 
cd /data/ros_ws/src/perception/sbpl_perception/src/scripts/tools/fat_dataset
python fat_pose_image.py --config config_docker.yaml
```

# Robot Testing
1. Running 6-Dof : 
```
python fat_pose_image.py --config config_dcker.yaml
```
2. Running 3-Dof:
```
python fat_pose_image.py --config config_can_dataset_docker.yaml 
```
3. Running with bag file (3dof) - 
```
roslaunch object_recognition_node pr2_conveyor_object_recognition.launch
rostopic pub /requested_object std_msgs/String "data: '004_sugar_box 005_tomato_soup_can 002_master_chef_can 006_mustard_bottle 010_potted_meat_can'"
cd /media/aditya/A69AFABA9AFA85D9/Cruzr/bagfiles/3dof_ycb
rosbag play 3dof_1_2020-03-04-14-17-00.bag  # Loads the model and other static stuf
```
* Time ~ 4s
4. Running with bag file (3dof conveyor tracking) -
```
rostopic pub /requested_object std_msgs/String "data: '035_power_drill'" # Loads the model and other static stuff
roslaunch object_recognition_node pr2_conveyor_moving_object_recognition.launch
cd /media/aditya/A69AFABA9AFA85D9/Cruzr/bagfiles/conveyor/multi_object/drill
rosbag play drill_1_2020-01-20-13-49-23.bag --clock
```
* Time < 1s
5. Running with bag file (3dof, CPU/OpenMPI) - 
```
Xvfb :5 -screen 0 800x600x24 & export DISPLAY=:5;
roslaunch object_recognition_node pr2_conveyor_object_recognition_cpu.launch
rostopic pub /requested_object std_msgs/String "data: '004_sugar_box'"
cd /media/aditya/A69AFABA9AFA85D9/Cruzr/bagfiles/3dof_ycb
rosbag play 3dof_1_2020-03-04-14-17-00.bag  # Loads the model and other static stuf
```
* Time ~ 130s

## Running Mask-RCNN
1. Build Docker image:
```
docker build -t maskrcnn_benchmark .
singularity build $SCRATCH/maskrcnn_benchmark.simg  docker://thecatalyst25/maskrcnn_benchmark
```
2. Start a job
```
interact -p GPU-small --gpu -t 8:00:00 --ntasks-per-node=1
```
or 
```
interact -p GPU-AI --gres=gpu:volta16:4 -t 8:00:00  --ntasks-per-node=4
```
or 
```
interact -p GPU --gres=gpu:p100:2 -t 8:00:00  --ntasks-per-node=2
```
3. Load singularity image
```
source /etc/profile.d/modules.sh
module load singularity
export SINGULARITY_CACHEDIR=$SCRATCH/.singularity
singularity shell -B /pylon5/ir5fq3p/likhache/aditya:/data/aditya --nv  $SCRATCH/maskrcnn_benchmark_2.simg
```
4. Run the code : 
```
cd /data/aditya/fb_mask_rcnn/maskrcnn-benchmark
source runme_ycb_mask_train
```
or
```
cd /data/aditya/fb_mask_rcnn/maskrcnn-benchmark
source runme_ycb_mask_multigpu_train 2
```

5. Start tensorboard (```ssh -L localhost:6006:localhost:6006 username@host``` in another terminal) : 
```
singularity shell -B /pylon5/ir5fq3p/likhache/aditya:/data/aditya --nv  $SCRATCH/maskrcnn_benchmark_2.simg
cd /pylon5/ir5fq3p/likhache/aditya/fb_mask_rcnn/maskrcnn-benchmark
python -m tensorboard.main --logdir ./logs
```

## Generating Conveyor Dataset
1. Collect bag files with required information from PR2:
```
rosbag record /camera/depth/camera_info /camera/depth/image /camera/depth/points /camera/rgb/camera_info /camera/rgb/image_color /tf -o sugar_1.bag
```
2. Generate color images, depth image and registered depth image from the bag data by using the python script  and playing the bag file (change the output_path to as required) : 
```
rosbag play sugar_1_2020-01-20-13-37-47.bag
python image_node.py 
```
3. Generate labels. The rotation estimate for the first frame is provided by user and translation is computed from the mean of filtered point cloud containing only points belonging to the object on the conveyor. Change the model path and output path (in yaml file) and initial rotation as required (in utils.py). Also check in RVIZ if filtered point cloud and point cloud corresponding to the output pose are correct. Also labels may not be generated for all images that are collected, a start index and filter according to number of points in the point cloud is set. Note that the final pose annotation is in the ```/base_footprint``` frame of the robot:
```
python image_node.py --label_images --config config_conveyor.yaml
```
3. Do this for all bag files and generate the folder with all required GT info in the following structure :
```
conveyor_dataset/
  sugar_1/
     0.color.jpg
     0.depth.jpg
     0.mask.jpg
     0.pose.txt
  drill_1/
     ....
``` 
4. Compile all images and GT into COCO format : 
```
python convert_fat_coco.py 
```
5. Test PERCH : 
```
python fat_pose_image.py --config config_conveyor.yaml
```