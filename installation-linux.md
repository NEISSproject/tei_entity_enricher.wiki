## Step by Step Guide
*13.10.2025*

Due to software obsolescence, the installation routine has changed: On the one hand, all required packages are now installed in specific versions. On the other hand, the pre-trained BERT models available for fine-tuning in NTEE must now be downloaded manually and installed locally.

Unfortunately, the French model `Geotrend/bert-base-fr-cased` is no longer available at this time. As a replacement, `bert-base-multilingual-cased` can be used.

1. NTEE should be installed into a virtual environment. For this, you can use Python's [venv](https://docs.python.org/3/library/venv.html) package, if you already has Python 3.8 installed. Or download a [Miniconda installer](https://repo.anaconda.com/miniconda/) for Linux. The following explanations refer to an installation with Miniconda. Choose the version equipped with Python 3.8. Use default installation settings.
2. Create a virtual environment of your choice. In this environment Python 3.8 should be installed as well as Python's package manager [pip](https://pypi.org/project/pip/) and [git](https://git-scm.com/downloads) should be available. To create a new environment with Miniconda installed, open a conda terminal. There should be a line prefix `(base)`, meaning that currently the base environment is activated. Type: `conda create -n some_name python=3.8 pip git`. You can replace `some_name` with a name of your choice.
3. Activate this environment: `conda activate some_name`.
4. Set the packages pip, setuptools and wheel to specific versions: `pip install -U pip==23.0` and `pip install -U setuptools==67.3.1 & pip install -U wheel==0.37.1`.
5. Create a project folder anywhere in your file system and get to this folder in your terminal.
6. Copy `new_requirements.txt` from the [Unibox folder](https://unibox.uni-rostock.de/getlink/fiWt8cVBWYL9ANEb9Ra89e/) into your project folder and install the pip packages listed in this file: `pip install -r new_requirements.txt`. Depending on the performance of your system, this could take up to 10 minutes. If an error occurs, see subsection [Troubleshooting](#troubleshooting) below on this page, find a solution and repeat this step.
7. Get NTEE and the incorporated NER Trainer (NTEE 1.1.1): `git clone -b 1.1.1 https://github.com/NEISSproject/tei_entity_enricher.git && git clone -b 1.2.6-ntee1.0.0 https://github.com/NEISSproject/tf2_neiss_nlp.git`. In the project folder there should be two subfolders now.
8. Change to the folder "tf2_neiss_nlp" and install the *tfneissnlp* package: `python -m setup develop`. After this, check the list of installed packages to confirm that *tfneissnlp* is installed correctly: `pip list`. The local "tf2_neiss_nlp" folder should be specified as the source of the package.
9. Change to the folder "tei_entity_enricher" and install the *tei-entity-enricher* package: `python -m setup develop`. After this, check the list of installed packages to confirm that *tei-entity-enricher* is installed correctly. The local "tei_entity_enricher" folder should be specified as the source of the package.
10. Download the necessary files of the models you want to use from the [Unibox folder](https://unibox.uni-rostock.de/getlink/fiWt8cVBWYL9ANEb9Ra89e/). You can use a model for German (`gbert-base.zip`), English (`bert-base-cased.zip`), Spanish (`bert-base-es-cased.zip`), and a multilingual model (`bert-base-multilingual-cased.zip`). Create the folder `<project folder>/ner_trainer/templates/hf_cache/`, unzip your selected archives and place the files inside the `hf_cache` folder. Inside the cache folder there should be no folders but only the files, which are named with random alphanumeric strings.

At this Point it is possible to start NTEE by changing to the project folder and typing: `ntee-start`. Four warning messages concerning CUDA and missing GPU support can be ignored in the starting process. Finally the user interface is accessible from a browser, which should open automatically.

## Step by Step Guide (outdated)
1. NTEE should be installed into a virtual environment. For this, you can use Python's [venv](https://docs.python.org/3/library/venv.html) package, if you already has Python 3.8 installed. Or download a [Miniconda installer](https://docs.conda.io/en/latest/miniconda.html#linux-installers) for Linux. The following explanations refer to an installation with Miniconda. Choose the version equipped with Python 3.8. Use default installation settings.
2. Create a virtual environment of your choice. In this environment Python 3.8 should be installed as well as Python's package manager [pip](https://pypi.org/project/pip/) and [git](https://git-scm.com/downloads). To create a new environment with Miniconda installed, open a terminal. There should be a line prefix `(base)`, meaning that currently the base environment is activated. Type: `conda create -n some_name python=3.8 pip git`. You can replace `some_name` with a name of your choice.
3. Activate this environment: `conda activate some_name`.
4. Update pip and the package *setuptools*: `pip install -U pip setuptools`.
5. Create a project folder anywhere in your file system and get to this folder in your terminal.
6. Get NTEE and the incorporated NER Trainer (NTEE 1.1.0): `git clone -b 1.1.1 https://github.com/NEISSproject/tei_entity_enricher.git && git clone -b 1.2.6-ntee1.0.0 https://github.com/NEISSproject/tf2_neiss_nlp.git`. In the project folder there should be two subfolders now.
7. Change to the folder "tf2_neiss_nlp" and install the required packages for the NER Trainer: `pip install -r requirements.txt`. Depending on the performance of your system, this could take up to 10 minutes. If an error occurs, see subsection [Troubleshooting](#troubleshooting) below on this page, find a solution and repeat this step.
8. Install the *tfneissnlp* package itself: `python -m setup develop`. After this, check the list of installed packages to confirm that *tfneissnlp* is installed correctly: `pip list`. The local "tf2_neiss_nlp" folder should be specified as the source of the package.
9. Change to the folder "tei_entity_enricher". Install the required packages for NTEE: `pip install -r requirements.txt`.
10. Install the *tei-entity-enricher* package itself: `python -m setup develop`. After this, check the list of installed packages to confirm that *tei-entity-enricher* is installed correctly. The local "tei_entity_enricher" folder should be specified as the source of the package.

At this Point it is possible to start NTEE by changing to the project folder and typing: `ntee-start`. Four warning messages concerning CUDA and missing GPU support can be ignored in the starting process. Finally the user interface is accessible from a browser, which should open automatically.
## Troubleshooting
Errors in terminal: **error: command 'x86_64-linux-gnu-gcc' failed with exit status 1** [...] **ERROR: Failed building wheel for python-Levenshtein**
- Explanation: The Error occurs trying to install the pip package *python-Levenshtein* due to it' s dependency on an installed C++ compiler.
- Solution: Install *python3-dev* and *build-essential* as necessary support for compilation of C and C++ code: `sudo apt install python3-dev && sudo apt install build-essential`. If you are using the `python3.8` interpreter, the respective package is named `python3.8-dev`.
