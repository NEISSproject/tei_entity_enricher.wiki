### System Requirements
### Linux
### Windows
#### Step by Step Guide
1. Optional and recommend: Download a [Miniconda installer](https://docs.conda.io/en/latest/miniconda.html#windows-installers) for Windows. Choose a version equipped with Python 3.8. Use default installation settings. To get the Anaconda Prompt after installation process, create a shortcut (on desktop or elsewhere) to `cmd /c start "Anaconda Prompt" "C:\path\to\Miniconda3\Scripts\activate"`, replacing `C:\path\to\` with the actual path to your installation.
2. Optional and recommend: Create a virtual environment of your choice, i.e. via Python's [venv](https://docs.python.org/3/library/venv.html) package, if you already has Python installed, or in Miniconda. In this environment Python 3.8 should be installed as well as Python's package manager [pip](https://pypi.org/project/pip/) and [git](https://git-scm.com/downloads). To create a new environment in Miniconda open the Anaconda Prompt and type: `conda create -n some_name python=3.8 pip git`. You can replace `some_name` with a name of your choice. After that, activate this environment: `conda activate some_name`.
3. If you skipped the previous optional steps, open a terminal with Python 3.8, pip and git installed.
4. Update the package *setuptools*: `pip install -U setuptools`.
5. Create a project folder anywhere in your file system and get to this folder in your terminal.
6. Get NTEE and the incorporated NER Trainer: `git clone https://github.com/NEISSproject/tei_entity_enricher.git && git clone https://github.com/NEISSproject/tf2_neiss_nlp.git`. In the project folder there should be two subfolders now.
7. Change to the folder "tf2_neiss_nlp" and install the required packages for the NER Trainer: `pip install -r requirements.txt` If an error occurs, see subsubsecton [Troubleshooting](#troubleshooting), find a solution and repeat this step.
8. Install the *tfneissnlp* package itself: `python -m setup develop`. After this, check the list of installed packages to confirm that *tfneissnlp* is installed correctly: `pip list`.
9. Change to the folder "tei_entity_enricher" and install the required packages for NTEE: `pip install -r requirements.txt` If an error occurs, see subsubsecton [Troubleshooting](#troubleshooting), find a solution and repeat this step.
10. Install the *tei-entity-enricher* package itself: `python -m setup develop`. After this, check the list of installed packages to confirm that *tei-entity-enricher* is installed correctly.

At this Point it is possible to start NTEE by changing to the project folder and typing: `ntee-start`. Four warning messages concerning CUDA and missing GPU support can be ignored in the starting process. Finally the user interface is accessible from a browser, which should open automatically.
#### Troubleshooting
Error in terminal: **Microsoft Visual C++ 14.0 or greater is required.**
- Explanation: The Error occurs trying to install the pip package *python-Levenshtein* due to it' s dependency on an installed C++ compiler.
- Solution: Use `conda install python-Levenshtein` instead.

Error in terminal: **ModuleNotFoundError: No module named 'cairo'.**
- Explanation: *tba*
- Solution: Use `conda install pycairo` instead.
### Mac
#### Step by Step Guide
1. Optional and recommend: Download a [Miniconda installer](https://docs.conda.io/en/latest/miniconda.html#macosx-installers) for MacOSX (pkg file). Choose the version equipped with Python 3.8. Use default installation settings.
2. Optional and recommend: Open a terminal. Create a virtual environment of your choice, i.e. via Python's [venv](https://docs.python.org/3/library/venv.html) package, if you already has Python installed, or in Miniconda. In this environment Python 3.8 should be installed as well as Python's package manager [pip](https://pypi.org/project/pip/) and [git](https://git-scm.com/downloads). To create a new environment with Miniconda installed open a terminal. There should be a line prefix *(base)*, meaning that currently the base environment is activated. Type: `conda create -n some_name python=3.8 pip git`. You can replace `some_name` with a name of your choice. After that, activate this environment: `conda activate some_name`.
3. If you skipped the previous optional steps, open a terminal with Python 3.8, pip and git installed.
4. Update the package *setuptools*: `pip install -U setuptools`.
5. Create a project folder anywhere in your file system and get to this folder in your terminal.
6. Get NTEE and the incorporated NER Trainer: `git clone https://github.com/NEISSproject/tei_entity_enricher.git && git clone https://github.com/NEISSproject/tf2_neiss_nlp.git`. In the project folder there should be two subfolders now.
7. Change to the folder "tf2_neiss_nlp" and install the required packages for the NER Trainer: `pip install -r requirements.txt` If an error occurs, see subsubsecton [Troubleshooting](#troubleshooting), find a solution and repeat this step.
8. Install the *tfneissnlp* package itself: `python -m setup develop`. After this, check the list of installed packages to confirm that *tfneissnlp* is installed correctly: `pip list`.
9. Change to the folder "tei_entity_enricher" and install the required packages for NTEE: `pip install -r requirements.txt` If an error occurs, see subsubsecton [Troubleshooting](#troubleshooting), find a solution and repeat this step.
10. Install the *tei-entity-enricher* package itself: `python -m setup develop`. After this, check the list of installed packages to confirm that *tei-entity-enricher* is installed correctly.

At this Point it is possible to start NTEE by changing to the project folder and typing: `ntee-start`. Four warning messages concerning CUDA and missing GPU support can be ignored in the starting process. Finally the user interface is accessible from a browser, which should open automatically.
#### Troubleshooting
No Errors known at the moment.