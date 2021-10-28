### Linux
### Windows
#### Step by Step Guide
1. Optional: Download a [Miniconda installer](https://docs.conda.io/en/latest/miniconda.html#windows-installers) for Windows. Choose a version equipped with Python 3.8. Use default installation settings. To get the Anaconda Prompt after installation process, create a shortcut (on desktop or elsewhere) to `cmd /c start "Anaconda Prompt" "C:\path\to\Miniconda3\Scripts\activate"`, replacing `C:\path\to\` with the actual path to your installation.
2. Optional: Create a virtual environment of your choice, i.e. via Python's [venv](https://docs.python.org/3/library/venv.html) package, if you already has Python installed, or in Miniconda. In this environment Python 3.8 should be installed as well as Python's package manager Pip and the versioning software Git. To create a new environment in Miniconda open the Anaconda Prompt and type: `conda create -n some_name python=3.8 pip git`. You can replace `some_name` with a name of your choice. After that, activate this environment: `conda activate some_name`.
#### Errors
### Mac