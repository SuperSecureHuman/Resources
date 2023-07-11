# Setting up nvidia tools on linux (not distro spefic)

Setting up CUDA, CUDnn and tensorrt

## Nvidia driver

Download the nvidia driver for your distro. This can be usually done with the distro's package manager, or can be downloaded from nvidia's website.

Side note: Before you download nvidia driver, go to CUDA downloads page and download the required version. That usually comes with nvidia driver, which is recommended to use with that version of CUDA.

## CUDA 

Download the run file for cuda (I am not sure how will the rpm/deb files work, but I find run file being better during all my installs)

Here, you can install the driver along with CUDA toolkit. You can even opt-out of this.

Assuming cuda.run was the downloaded file:

```shell
sudo sh cuda.run
```

Note - In case your GCC version is higher than what it needs, the cuda installer will error out. In that case, append --override to the above command.

Its better to leave the cuda installation at its default directory - /usr/local/cuda

The folder /usr/local/cuda is a symbolic link to another folder over there. You can change the symbolic link to change the cuda versions.

You have to edit your startup profile to include the cuda components.

I've edited /etc/profile, and added the following

```
# Vars for nvidia things
export CUDA_HOME=/usr/local/cuda
export PATH=${CUDA_HOME}/bin:${PATH}
export LD_LIBRARY_PATH=${CUDA_HOME}/lib64:$LD_LIBRARY_PATH

```

## CUDnn

For CUDnn, go to the downloads page, and download the tar file for linux (not sure how rpm and deb packages work)

Untar the archive and go into that folder

```shell
# To untar
tar -xvf cudnn.tar.xz
```
 
 Inside the folder you will find 2 sub folders - inculde, lib
 
 You have to copy the entire contents of include into the cuda's lib folder
 
 ```shell
 # Assuming current working directory is cudnn root folder
 
 sudo cp include/* /usr/local/cuda/include/
 ```
 
 Same can be done for lib folder, but doing so will break the symbolic links. Then after copying you have to manually re-link.
 
 To avoid that, we can tar that one folder, and untar it in the destination.
 
 ```shell
 # Assuming current working directory is cudnn root folder
 cd lib
 
 tar -czvf lib.tgz *
 
 # This will create a single archive will all the files that we need
 
 sudo cp lib.tgz /usr/local/cuda/lib64
 
 cd /usr/local/cuda/lib64
 
 sudo tar -xvf lib.tgz
 ```
 Run `sudo ldconfig` to see if there are any library errors
 
 CUDnn should be installed now.
 
 ## Tensorrt
 
 Download the tar archive, and unarchive it
 
 I prefer keeping that folder in /usr/local, and having a symbolic link just like cuda
 
 ![image](https://user-images.githubusercontent.com/88489071/185088328-76b17019-d472-4ca5-8b7c-a1bae41ea4de.png)
 
 After you have moved it to a proper, fixed place, add the following to the path
 
 Adding tensorrt libs to path
 
 I have added these in /etc/profile
 
 
 ```shell
 export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/tensorrt/lib/
 ```
 
 Run `sudo ldconfig` to see if there are any library errors
 
 In the tensorrt folder, go to samples, pick a sample, go into that folder and compile it (`make` command)
 
 The output will be stored in {tensorrt_root}/bin
 
 You can simply run that output file to see if your tensorrt is working or not.
 
 ## Setting tensorrt with python
 
 Pip install the whl files from the following subfolders (do check the python version)
 
 {tensorrt_root}/python
 {tensorrt_root}/uff
 {tensorrt_root}/graphsurgon
 {tensorrt_root}/onnx_graphsurgeon
 
 Install nvidia's pip repo to get some more nvidia-python stuff
 
 ```shell
 pip install nvidia-pyindex 
 ```
 
 Now you have to install pycuda from nvidia repos
 
 ```shell
 pip install pycuda
 ```
 
 On sucessfull install, you should be able to do this
 
 ![image](https://user-images.githubusercontent.com/88489071/185091520-4c8136aa-6fae-4a17-b71c-83207973ee4e.png)

