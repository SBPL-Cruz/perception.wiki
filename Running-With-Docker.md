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
  docker pull thecatalyst25/perch_debug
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