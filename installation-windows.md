## Step by Step Guide
1. NTEE should be installed into a virtual environment. For this, you can use i.e. Python's [venv](https://docs.python.org/3/library/venv.html) package, if you already has Python 3.8 installed. Or download a [Miniconda installer](https://docs.conda.io/en/latest/miniconda.html#windows-installers) for Windows. The following explanations refer to an installation with Miniconda. Choose the version equipped with Python 3.8. Use default installation settings. To get the Anaconda Prompt after installation process, create a shortcut (on desktop or elsewhere) to `cmd /c start "Anaconda Prompt" "C:\path\to\Miniconda3\Scripts\activate"`, replacing `C:\path\to\` with the actual path to your installation.
2. Create a virtual environment of your choice. In this environment Python 3.8 should be installed as well as Python's package manager [pip](https://pypi.org/project/pip/) and [git](https://git-scm.com/downloads). To create a new environment with Miniconda installed, open the Anaconda Prompt. There should be a line prefix `(base)`, meaning that currently the base environment is activated. Type: `conda create -n some_name python=3.8 pip git`. You can replace `some_name` with a name of your choice.
3. Activate this environment: `conda activate some_name`.
4. Update pip and the package *setuptools*: `python -m pip install -U pip && pip install -U setuptools`.
5. Create a project folder anywhere in your file system and get to this folder in your terminal.
6. Get NTEE and the incorporated NER Trainer (NTEE 1.1.0): `git clone -b 1.1.1 https://github.com/NEISSproject/tei_entity_enricher.git && git clone -b 1.2.6-ntee1.0.0 https://github.com/NEISSproject/tf2_neiss_nlp.git`. In the project folder there should be two subfolders now.
7. Change to the folder "tf2_neiss_nlp" and install the required packages for the NER Trainer: `pip install -r requirements.txt` Depending on the performance of your system, this could take up to 10 minutes. If an error occurs, see subsection [Troubleshooting](#troubleshooting) below on this page, find a solution and repeat this step.
8. Install the *tfneissnlp* package itself: `python -m setup develop`. After this, check the list of installed packages to confirm that *tfneissnlp* is installed correctly: `pip list`. The local "tf2_neiss_nlp" folder should be specified as the source of the package.
9. Change to the folder "tei_entity_enricher". Install the required packages for NTEE: `pip install -r requirements.txt`.
10. Install the *tei-entity-enricher* package itself: `python -m setup develop`. After this, check the list of installed packages to confirm that *tei-entity-enricher* is installed correctly. The local "tei_entity_enricher" folder should be specified as the source of the package.

At this Point it is possible to start NTEE by changing to the project folder and typing: `ntee-start`. Four warning messages concerning CUDA and missing GPU support can be ignored in the starting process. Finally the user interface is accessible from a browser, which should open automatically.
## Troubleshooting
Error in terminal: **Microsoft Visual C++ 14.0 or greater is required.**
- Explanation: The Error occurs trying to install the pip package *python-Levenshtein* due to it' s dependency on an installed C++ compiler.
- Solution: Use `conda install python-Levenshtein` instead.
