# **idea.deploy** installation steps

The *idea.deploy* framework has been constantly tested and used on Linux and MacOS environments using AMD, Intel and Apple Silicon CPUs, as well as AMD, nVIDIA and Apple Silicon GPUs. As long as the M1 architecture is concerned the only tested python version is the one provided by Home-brew and used through the Rosetta2 compatibility layer.

## Unix environment installation

### Linux Requirements
#### CUDA Toolkit and Driver
#### OpenCL ICD

### MacOS Requirements
#### Xcode
So far, the installation has been only tested on MacOS installation with Xcode. The idea is that this should provide the basic libraries to compile the OpenCL generated kernels.

### Installation Steps
1. Clone the **idea.deploy** repository
```bash
$ git clone https://github.com/lullimat/idea.deploy
```
2. Run the installation script and follow the instructions
```bash
$ bash ./idpy-init.sh
````

At this point you will have the python virtual environment installed together with a few aliases that are sourced through your `~/.bashrc`.

### Starting the Jupyter server

## Windows Installation
Work in progress...