# **idea.deploy** installation steps

The **idea.deploy** framework has been constantly tested and used on Linux and MacOS environments using AMD, Intel and Apple Silicon CPUs, as well as AMD, nVIDIA and Apple Silicon GPUs. As long as the M1 architecture is concerned the only tested python version is the one provided by Home-brew and used through the Rosetta2 compatibility layer.

As of now, **idea.deploy** can be installed on Unix-like systems, such as Linux and MaxOS and it requires bash, Python3 and the necessary libraries for the compilation of pyopencl and pycuda.

The installation of the **idea.deploy** framework basically consists in the creation of a Python virtual environment, **idpy**, and the local compilation of pyopencl and pycuda. An important feature of the installation is that all the new files are contained in a single directory so that the uninstall procedure simply and safely amounts to removing a single directory. Further modifications concern the addition of a Jupyter kernel and the appending of a few lines in the `~/.bashrc` in order to source some aliases. Both the Jupyter kernel and the appended lines are removed by the uninstall script.

## Unix environment installation
The main requirement is to use a `bash` shell environment with a `~/.bashrc` file that is loaded by each terminal session.

### Python
Python is the backbone of the whole **idea.deploy** project.
Python 3 is the basic requirement and the codebase has been tested with Python 3.5, 3.6, 3.7, 3.8 and 3.9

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
At the end of the execution of this script some unit tests to check the state of the installation.

At this point you will have the python virtual environment installed together with a few aliases that are sourced through your `~/.bashrc`. The aliases needed for the installation process are
- `idpy-go`: taking the user to the root directory of the **idea.deploy** framework
- `idpy-load`: loading the **idea.deploy** python virtual environment from anywhere in the filesystem
- `idpy-jupyter`: starting the Jupyter server associated to the **idea.deploy** virtual environment from anywhere in the filesystem. It should be called after the environment has been loaded with `idpy-load`

Please, feel free to send a request to support different shell environments or to provide your solution.

### Starting the Jupyter server
Assuming that the installation process has gone smoothly, the standard way to use **idpy**, the **idea.deploy** python virtual environment, together with a Jupyter server is to
1. Get into the root directory
```bash
$ idpy-go
```
2. Load the Python virtual environment
```bash
$ idpy-load
```
3. Launch the Jupyter server
```bash
$ idpy-jupyter
```
4. The terminal will prompt a url for the server that can be copied and pasted in any browser for accessing the notebooks. In the current experience, Firefox and Chrome deliver the best performance, while Safari can yield some issues, especially in the interaction with the Jupyter widgets/notebook extensions.

If one plans for a long use of the Jupyter server then one can execute the steps above in a screen session to be put in the background.

### Aliases
The installation procedure

### Uninstall
These are the steps to undo the modifications to the system introduced during the installation process
1. Go to the **idea.deploy** root directory
```bash
$ idpy-go
```
2. Launch the clean script
```bash
$ bash ./idpy-clean.sh
```

## Windows Installation
Work in progress...
The above procedure has not yet been tested/modified for a Windows environment.