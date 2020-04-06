## Deploying the msci_ml Project
Deploying this project will look different than deploying many other coding projects as we are building machine learning models to be trained rather than software that is intended to be installed.

## Prerequisites
- Experience with terminal or powershell
- [Python 3.7.6](https://www.python.org/downloads/release/python-376/)
- [pipenv](https://github.com/pypa/pipenv)
- The master branch of this repository, cloned to your computer.

## How to Install msci_ml
### 1. Install [Python 3.7.6](https://www.python.org/downloads/release/python-376/)
### 2. Install `pipenv`

On *macOS*, run the following in your terminal: `brew install pipenv`

On *Windows*, run the following in Powershell: `pip install pipenv`

Then run: `set PATH=%PATH%;set PATH=%PATH%;'c:\users\MAHMUD\appdata\local\programs\python\python36-32\Scripts'`

Refer to the [pipenv documentation](https://pipenv.pypa.io/en/latest/) for more in-depth information on how to install pipenv.

### 3. Clone `msci_ml` repository
Clone the master branch of the repository to your system and navigate to it using Powershell/terminal.

### 4. Install Dependencies
Once pipenv is installed, it will handle all of the Python packages that need to be installed in order for the code itself to run. From the root folder of the repository, run `pipenv install` from your Powershell/terminal. Pipenv is now creating a virtual environment and installing the necessary dependencies. This may take some time.

### 5. Open the virtual environment
In Powershell/terminal, run `pipenv shell` which opens the virtual environment that was just created. Note that all of the commands that are run in this terminal session will be in the virtual environment until you either hit `CTRL + C` or type `quit`. 

### 6. Open Jupyter Lab
While some of the code in this project is written in standard Python `.py` files, the machine learning code was developed and tested in Jupyter Notebook/Lab files `.ipynb` that are edited in a web browser interface called Jupyter Lab. To edit and run these, in your virtual environment run `jupyter lab`. This will open a web browser and present you with a file explorer and an interactive text editor.

### 7. Run a `.ipynb` file
There are many aspects to this project that are spread across multiple Jupyter Notebook/Lab files. Find the one that interests you and have at it!

### 8. Familiarize yourself with the repository structure
The code is organized into many folders which are described in the `README.md` file on the repository root.