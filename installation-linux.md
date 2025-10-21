## Step by Step Guide
*v1.1.2, 21.10.2025*

Due to software obsolescence, the installation routine has changed: On the one hand, all required packages are now installed in specific versions. On the other hand, a manually adepted version of the *transformers* package has to be installed locally.

1. NTEE should be installed into a virtual environment. For this, you can use Python's [venv](https://docs.python.org/3/library/venv.html) package, if you already has Python 3.8 installed. Or download a [Miniconda installer](https://repo.anaconda.com/miniconda/) for Linux. The following explanations refer to an installation with Miniconda. Choose a version equipped with Python 3.8. Use default installation settings.
2. Create a virtual environment of your choice. In this environment Python 3.8 should be installed as well as Python's package manager [pip](https://pypi.org/project/pip/) and [git](https://git-scm.com/downloads) should be available. To create a new environment with Miniconda installed, open a conda terminal. There should be a line prefix `(base)`, meaning that currently the base environment is activated. Type: `conda create -n some_name python=3.8 pip git`. You can replace `some_name` with a name of your choice.
3. Activate this environment: `conda activate some_name`.
4. Set the packages pip, setuptools and wheel to specific versions: `pip install -U pip==23.0` and `pip install -U setuptools==67.3.1 & pip install -U wheel==0.37.1`.
5. Create a project folder anywhere in your file system and get to this folder in your terminal.
6. Copy `ntee_requirements.txt` from the [Unibox folder](https://unibox.uni-rostock.de/getlink/fiWt8cVBWYL9ANEb9Ra89e/) into your project folder and install the pip packages listed in this file: `pip install -r ntee_requirements.txt`. Depending on the performance of your system, this could take up to 10 minutes. If an error occurs, see subsection [Troubleshooting](#troubleshooting) below on this page, find a solution and repeat this step.
7. Get the *transformers* package from the [Unibox folder](https://unibox.uni-rostock.de/getlink/fiWt8cVBWYL9ANEb9Ra89e/), unzip the archive and place the "transformers" folder (containing `setup.py` and other files and folders) into your project folder.
8. Get NTEE and the incorporated NER Trainer (NTEE 1.1.2): `git clone -b 1.1.2 https://github.com/NEISSproject/tei_entity_enricher.git && git clone -b 1.2.6-ntee1.0.0 https://github.com/NEISSproject/tf2_neiss_nlp.git`. In the project folder there should be three subfolders now.
9. Change to the folder "transformers" and install the *transformers* package: `pip install -e .`. After this, check the list of installed packages to confirm that *transformers* is installed correctly: `pip list`. The local "transformers" folder should be specified as the source of the package.
10. Change to the folder "tf2_neiss_nlp" and install the *tfneissnlp* package: `python -m setup develop`. After this, check the list of installed packages to confirm that *tfneissnlp* is installed correctly: `pip list`. The local "tf2_neiss_nlp" folder should be specified as the source of the package.
11. Change to the folder "tei_entity_enricher" and install the *tei-entity-enricher* package: `python -m setup develop`. After this, check the list of installed packages to confirm that *tei-entity-enricher* is installed correctly. The local "tei_entity_enricher" folder should be specified as the source of the package.

At this Point it is possible to start NTEE by changing to the project folder and typing: `ntee-start`. Four warning messages concerning CUDA and missing GPU support can be ignored in the starting process. Finally the user interface is accessible from a browser, which should open automatically.

## Troubleshooting
Errors in terminal: **error: command 'x86_64-linux-gnu-gcc' failed with exit status 1** [...] **ERROR: Failed building wheel for python-Levenshtein**
- Explanation: The Error occurs trying to install the pip package *python-Levenshtein* due to it' s dependency on an installed C++ compiler.
- Solution: Install *python3-dev* and *build-essential* as necessary support for compilation of C and C++ code: `sudo apt install python3-dev && sudo apt install build-essential`. If you are using the `python3.8` interpreter, the respective package is named `python3.8-dev`.
