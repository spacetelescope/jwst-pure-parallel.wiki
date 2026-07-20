This page provide detailed instructions for the installation of the jwpure package

## Install Miniconda

Download and install Miniconda (Python 3.x version) from the official [website](https://docs.conda.io/en/latest/miniconda.html).

Follow the installation instructions for your operating system (Linux, macOS, or Windows). During installation, allow the installer to initialize Miniconda by modifying your shell startup file (e.g., .bashrc, .zshrc, or .bash_profile).

## Start a New Shell Session
After installation, open a new terminal or shell session so that the environment variable changes (e.g., adding conda to your system PATH) take effect. 

To verify that conda is correctly installed and available, run:

``
conda --version
``
You should see something like `conda 26.5.3` (or whatever version is installed)

## Clone the Package Repository
Next, clone the GitHub repository that contains the source code for the JWST Pure Parallel package:

``
git clone https://github.com/spacetelescope/jwst-pure-parallel.git
``

Then navigate into the cloned directory:

``
cd jwst-pure-parallel
``

## Create the Conda Environment
Inside the repository directory, create the ``jwpure`` Conda environment using the provided ``environment.yml`` file:

``
conda env create -f environment.yml
``
This command will create a new environment named ``jwpure`` and install all required dependencies.
You may need to accept the term of service for anaconda by pressing `a` at the prompt

## Activate the Environment
Once the environment is created, activate it:

``
conda activate jwpure
``

You should now be working within the ``jwpure environment``, and the software dependencies required by the JWST-Pure-Parallel package will be available.

## Test the installation

To test the installation, we provide a simple example that demonstrates basic functionality of the package.

1. Copy the following code snippet into a new file named  ``test_jwpure.py``

````python
from jwpure.analyze import Scenario

slot, config, visit = Scenario.constraint_parameters()
scenario = Scenario()
constraint = (
        (slot.inst != 'NIRCam') &
        (slot.slotdur.between(300, 900)) &
        (config.nslot >= 5) &
        (visit.nconfig >= 3)
)
scenario.allocate_slots(constraint)
scenario.summarize()

````

2. In the terminal run the script with the command: `python test_jwpure.py`
3. After a few seconds, a summary of the results should be displayed in the terminal:
````
cycle pure_subset nslot nconfig nvisit hours
----- ----------- ----- ------- ------ -----
    1           0 24249    6600   2186  2993
    1           1    15       3      1     1
    2           0 18234    4980   1826  2151
    2           1    92      16      5    10
    3           0 16868    3975   1648  2557
    3           1   109      10      3    14
    4           0 21796    5796   2018  3598
    4           1   180      34     11    20
    5           0 19936    4923   1957  2980
    5           1    64       4      1    10

````