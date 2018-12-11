## scijava-jupyter-kernel: https://github.com/scijava/scijava-jupyter-kernel
### Installation
* Install Anaconda: https://www.anaconda.com/download/#macos
### Install scijava-jupyter-kernel with :
*  Add the conda-forge channel
* * conda config --add channels conda-forge
*  Create an isolated environment called `java_env` or as you wish and install the kernel
* * conda create --name java_env scijava-jupyter-kernel
### Usage :
*  Activate the `java_env` environment
* * source activate java_env
*  Check the kernel has been installed
* * jupyter kernelspec list
*  Launch your Jupyter client
* * jupyter notebook