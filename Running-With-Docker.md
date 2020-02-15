1. Install docker with nvidia access. Follow steps [here](https://github.com/NVIDIA/nvidia-docker/) or [here](https://github.com/NVIDIA/nvidia-docker/wiki/Installation-(version-2.0)) depending on your Docker version.

2. If you are editing the code: 
* Clone this repo which contains the code locally : 
  ```
  git clone https://github.com/SBPL-Cruz
  ```
3. For using the release version : 
 * Pull the latest image 
  ```
  ```
 * Run it using this command : 
  ```
docker run --runtime nvidia -it --net=host -v /maskrcnn-benchmark/ycb_trained_models:/data/models -v /Datasets/YCB_Video_Dataset/:/data/YCB_Video_Dataset -v  /media/aditya/A69AFABA9AFA85D9/Cruzr/code/DOPE/catkin_ws/src/perception/docker/perch_outputs/:/data/perch_output -v /media/aditya/A69AFABA9AFA85D9/Cruzr/code/DOPE/catkin_ws/src/perception/docker/python_outputs/:/data/model_outputs  perch:latest 
  ```
