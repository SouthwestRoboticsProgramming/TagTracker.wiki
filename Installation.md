The steps for installation use Anaconda for a virtual environment. Other python virtual environments but Anaconda has worked well for 2129 Ultraviolet. Make sure you are using python 3.8 as this is compatible with all of the dependencies.

1. **Install Anaconda** using the steps listed on [docs.anaconda.com](https://docs.anaconda.com/anaconda/install/index.html).

2. **Create an Anaconda virtual environment**, this lets us have a specific version of python set up for AprilTag processing. <br>
On Linux, run the command `conda create -n apriltags python=3.8`. <br>
On Windows, open the Anaconda Command Prompt through the start menu. Once this is open, run the command `conda create -n apriltags python=3.8`.

3. **Activate the Anaconda environment** to start installing dependencies <br>
In either the Linux shell or the Anaconda Command Prompt, run the command `conda activate apriltags`.

4. **Install dependencies using PIP** <br>
In either the Linux shell or the Anaconda Command Prompt, run the command 

WIP
TODO: Remember steps to clone