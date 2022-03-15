# Installation

## Prequisites

You must install the following tools:

* [Visual Studio Code](https://code.visualstudio.com/)
* [Git](https://git-scm.com/downloads)
* [miniconda3](https://docs.conda.io/en/latest/miniconda.html)
* [UMLet](https://www.umlet.com/)

## Installation python environnement
* install miniconda3 for python version 3.8
* `conda create -n ms2 python=3.8`
* `conda activate ms2`
* `conda install pip=latest`
* `pip install PyQt5 qt5-applications qt5-tools`
* if : "ImportError: DLL load failed" :

    * `- pip uninstall PyQt5 qt5-applications qt5-tools`

    * `- pip install PyQt5 qt5-applications qt5-tools`
* `conda install -c conda-forge appdirs toml xlrd`