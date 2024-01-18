
# **CONDA setup**

* Ensure everydependency is isolated inside conda environment. This include C++, PyTorch, Torchvision and CUDA.

```
conda create -p /data/scanavan/saandeep/OpenFace2.0/envs/openface python=3.10
conda activate /data/scanavan/saandeep/OpenFace2.0/envs/openface
```

* Install GCC depending on the PyTorch + CUDA version you would like to use. For e.g., If you have an older CUDA version and building the latest PyTorch from source, then GNU compiler will throw an error.
```
conda install gcc_linux-64=11.2.0 gxx_linux-64=11.2.0
conda install cmake tbb jpeg libpng libtiff mkl mkl-include
echo export CC="/data/scanavan/saandeep/OpenFace2.0/envs/openface/bin/x86_64-conda-linux-gnu-cc" >> ~/.bashrc
echo export CXX="/data/scanavan/saandeep/OpenFace2.0/envs/openface/bin/x86_64-conda-linux-gnu-c++" >> ~/.bashrc
source ~/.bashrc
```


# **OpenBLAS**
* Fortunately, anaconda channel provides precompiled OpenBLAS which can be used in C++ program. Building OpenBLAS from source is cumbersome.
```
conda install -c anaconda openblas
```

## **OpenBLAS variables**

* Post install, make note of the variables that will be required to link OpenFace. 
* *OpenBLAS_LIB*: `/data/scanavan/saandeep/OpenFace2.0/envs/openface/lib/libopenblas.so`
* *OpenBLAS_INCLUDE_DIR*: `/data/scanavan/saandeep/OpenFace2.0/envs/openface/include`

# **OpenCV**
* Set your `install_dir` where all external libraries will be installed.

* Download the OpenCV 4.1 version.
```
wget https://github.com/opencv/opencv/archive/4.1.0.zip
unzip 4.1.0.zip
mkdir build
cd build
```

* Install dependencies (If it throws related error)
```
conda install -c conda-forge gtk2
conda install -c anaconda pkg-config ffmpeg gtk2 tbb tbbtiff

```

* Build it using
```
cmake -D CMAKE_BUILD_TYPE=RELEASE \
-D CMAKE_INSTALL_PREFIX=/shares/rra_sarkar-2135-1003-00/faces/OpenFace/installs/OpenCV-"4.1.0" \
-D INSTALL_C_EXAMPLES=ON \
-D INSTALL_PYTHON_EXAMPLES=ON \
-D WITH_TBB=ON \
-D WITH_V4L=ON \
-D OPENCV_PYTHON3_INSTALL_PATH=/shares/rra_sarkar-2135-1003-00/faces/OpenFace/installs/OpenCV-4.1.0-py3/lib/python3.5/site-packages \
-D BUILD_TIFF=ON \
-D JPEG_INCLUDE_DIR=/home/r/rra-saandeepaath/.conda/envs/openface/include \
-D JPEG_LIBRARY=/home/r/rra-saandeepaath/.conda/envs/openface/lib/libjpeg.so \
-D PNG_LIBRARY=/home/r/rra-saandeepaath/.conda/envs/openface/lib/libpng.so \
-D PNG_PNG_INCLUDE_DIR=/home/r/rra-saandeepaath/.conda/envs/openface/include \
-D ZLIB_LIBRARY=/home/r/rra-saandeepaath/.conda/envs/openface/lib/libz.so \
-D ZLIB_INCLUDE_DIR=/home/r/rra-saandeepaath/.conda/envs/openface/include \
-D GTK2_INCLUDE_DIRS=/home/r/rra-saandeepaath/.conda/envs/openface/include/gtk-2.0 \
-D GTK2_LIBRARIES=/home/r/rra-saandeepaath/.conda/envs/openface/lib/libgtk-x11-2.0.so \
-D ENABLE_PRECOMPILED_HEADERS=OFF \
-D BUILD_EXAMPLES=ON ..

make -j8 && make install
```



* Set the required PATHS
```
export LD_LIBRARY_PATH=<install_dir>/OpenCV-4.1.0/lib64:$LD_LIBRARY_PATH
export PKG_CONFIG_PATH=<install_dir>/OpenCV-4.1.0/lib64/pkgconfig:$PKG_CONFIG_PATH
source ~/.bashrc
```

# **dlib**

* Download and extract dlib 19.13
```
wget http://dlib.net/files/dlib-19.13.tar.bz2;
tar xf dlib-19.13.tar.bz2;
cd dlib-19.13;
mkdir build;
cd build;
```

* Build it using
```
cmake -DBUILD_SHARED_LIBS=1 ..
make
make install DESTDIR=<install_dir>/dlib
```

* Set PATH variables
```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:=<install_dir>/dlib/usr/local/lib64
```

# **OpenFace2.0**

* If you just want to build OpenFace executables, follow the step.

* Clone the repo
```
git clone https://github.com/TadasBaltrusaitis/OpenFace.git
cd OpenFace
mkdir build
cd build
```

* Build it and explicitly set the paths of external libs installed within conda env locally.
```
cmake \
-D OpenBLAS_DIR=/home/r/rra-saandeepaath/.conda/envs/openface/lib/cmake/openblas \
-D OpenBLAS_LIB=/home/r/rra-saandeepaath/.conda/envs/openface/lib/libopenblas.so \
-D OpenBLAS_INCLUDE_DIR=/home/r/rra-saandeepaath/.conda/envs/openface/include \
-D OpenCV_DIR=/shares/rra_sarkar-2135-1003-00/faces/OpenFace/installs/OpenCV-4.1.0/lib64/cmake/opencv4 \
-D OpenCV_LIBRARIES=/shares/rra_sarkar-2135-1003-00/faces/OpenFace/installs/OpenCV-4.1.0/lib64 \
-D OpenCV_INCLUDE_DIRS=/shares/rra_sarkar-2135-1003-00/faces/OpenFace/installs/OpenCV-4.1.0/include \
-D dlib_DIR=/shares/rra_sarkar-2135-1003-00/faces/OpenFace/installs/dlib/usr/local/lib64/cmake/dlib \
..

make
```



# **Build PyTorch+CUDA from source**

### **Some Background**
To ensure you can build a Torchlib library and use it in your correspoding `.py` file later, it is important to ensure compatibility between `PyTorch` and `Torchlib` installation.

Typically, the precompiled binaries of PyTorch (via pip/conda) is sufficient to start using torchlib. But, this installation does not support any external C++ libraries such as OpenCV, OpenBLAS, Boost, which used by OpenFace tool.

To support these external libraries, the torchlib libraries must be `CXX_ABI` enabled. These are available in the [link](https://pytorch.org/get-started/locally/) and needs to be compiled from source. Select the `cxx11 ABI` version and follow the steps mentioned in the [tutorial](https://pytorch.org/cppdocs/installing.html). 

However, This wont support using the shared objects in the PyTorch files (`.py`) because PyTorch by default is `CXX_ABI` disabled. The only way to enable is to build PyTorch from source. 

**Therefore, you should build the latest PyTorch from source and enable `CXX_ABI` manually. Once you build PyTorch from source, you donot need a separate installation of libtorch.**

## **Build PyTorch from source**
* Ensure you have a clean installation of CUDA and nvcc. Check both versions by running the below command. Any error in either commands means they are not installed correctly.
```
nvidia-smi
nvcc --version
```

* For TorchOpenFace, ensure you maintain version compatibilty. Refer [link](https://github.com/pytorch/pytorch#from-source) to build PyTorch from source and requirements.

```
CUDA: 12.1
GCC: 11.2 (>=9.4)
PyTorch 2.3
```

* Set required CUDA variables for clean install
```
echo export CMAKE_PREFIX_PATH="data/scanavan/saandeep/OpenFace2.0/envs/openface" >> ~/.bashrc
echo export CUDA_NVCC_EXECUTABLE="/apps/cuda/cuda-12.1/bin/nvcc" >> ~/.bashrc
echo export CUDA_HOME="/apps/cuda/cuda-12.1" >> ~/.bashrc
echo export CUDNN_INCLUDE_PATH="/apps/cuda/cuda-12.1/include/" >> ~/.bashrc
echo export CUDNN_LIBRARY_PATH="/apps/cuda/cuda-12.1/lib64/" >> ~/.bashrc
echo export LIBRARY_PATH="/apps/cuda/cuda-12.1/lib64" >> ~/.bashrc
```

* Export CUDA paths
```
export PATH=/usr/local/cuda-12.3/bin:$PATH
export LD_LIBRARY_PATH=/usr/local/cuda-12.3/lib64:$LD_LIBRARY_PATH
source ~/.bashrc
```

* Workound- disable Conda's linkers. Creates errors otherwise
```
cd /data/scanavan/saandeep/OpenFace2.0/envs/openface/compiler_compat
mv ld ld-old
```

* Install
```
python setup.py install
```

* Enable conda linkers post installations
```
cd /data/scanavan/saandeep/OpenFace2.0/envs/openface/compiler_compat
mv ld-old ld
```
* Once installed, to access torchlib inside your cpp file, simply edit the `CMAKE_PREFIX_PATH` to directory where PyTorch was cloned to and built
```
SET(CMAKE_PREFIX_PATH <PyTorch-install_directory>)
find_package(Torch REQUIRED)
```

# **TorchOpenFace**

* Clone the current repo
```
git clone https://github.com/saandeepa93/TorchOpenFace.git
mkdir build
cd build
```

* Once again, build the repo by providing required paths 
```
cmake \
-D OpenBLAS_LIB=/data/scanavan/saandeep/OpenFace2.0/envs/openface/lib/libopenblas.so \
-D OpenBLAS_INCLUDE_DIR=/data/scanavan/saandeep/OpenFace2.0/envs/openface/include \
-D OpenCV_DIR=<install_dir>/OpenCV-4.1.0/lib64/cmake/opencv4 \
-D OpenCV_LIBRARIES=<install_dir>/OpenCV-4.1.0/lib64 \
-D OpenCV_INCLUDE_DIRS=<install_dir>/OpenCV-4.1.0/include \
-D dlib_DIR=<install_dir>/dlib/usr/local/lib64/cmake/dlib \
-D 
..

make
```


# **Instructions to run OpenFace on GAIVI**

* Activate Conda environment
```
conda activate /data/scanavan/saandeep/OpenFace2.0/envs/openface
```

* Enter build directory of OpenFace
```
cd /data/scanavan/saandeep/OpenFace2.0/OpenFace/build/
```

* Run sample code
```
./bin/FaceLandmarkImg -f ../imgs/sample.png -wild
```

* Check output in `./processed` directory.



# **Instructions to run TorchOpenFace on GAIVI**

* Enter build directory of OpenFace
```
cd /data/scanavan/saandeep/OpenFace2.0/TorchOpenFace
```

* Run sample code. This should take about 30 seconds to run.
```
sbatch t_run.sh
```

* Check the `slurm-<job-id>.slurm` file to see if there are any error. 


* If no errors, Output should be saved in `./data/processed` directory after some time.



# **OpenBLAS from source(NOT RECOMMENDED)**
## **OpenBLAS Installation**
* You need gfortran compiler to compile OpenBLAS from source. Check whether your machine has it.
```
gfortran --version
```

if the above command returns an error, install it by running.
```
conda install -c conda-forge gfortran_linux-64
```

* you can find the install path of gfortran by 
```
which gfortran
```

* Build OpenBLAS from source.
```
# download the OpenBLAS source
git clone https://github.com/xianyi/OpenBLAS

# compile the library
cd OpenBLAS
make FC=<output-of-which-gfortran>

```
* If the make command throws a `TARGET Error`, it needs a specific cpu TARGET. The most common CPU TARGET is `NEHALEM` for intel. You can try that.
```
make TARGET=NEHALEM FC=<output-of-which-gfortran>
```

* Install the library
```
make PREFIX=<your-install-dir> install
```

* Update system path information
```
export LD_LIBRARY_PATH=<your-install-dir>/lib/:$LD_LIBRARY_PATH
```

  * In your CMakeLists.txt, find OpenCV using the following line
  ```
  find_package(OpenBLAS REQUIRED PATHS "<your-install-dir>/lib/cmake/openblas" NO_DEFAULT_PATH)
  ```
* Due to version change in OpenBLAS installation, the libraries are found in `OpenBLAS_LIBRARIES` instead of `OpenBLAS_LIB`. Update this variable in any CMakeList file while linking OpenBLAS libraries

```
target_link_libraries(LandmarkDetector PUBLIC ${OpenCV_LIBS} ${OpenBLAS_LIBRARIES})
```


