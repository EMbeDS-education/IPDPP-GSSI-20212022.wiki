This page explains how to install Python and the Jupyter editor in your machine.

## Install Python
1. Visit the [download page of Python](https://www.python.org/downloads/release/python-386/)
2. Download the version 3.8.X of Python for your machine
3. Install the downloaded package
    1. If requested, select 'Add Python to PATH'
    2. If requested, disable path length limit
4. Test your Python installation
   1. Open a terminal (Unix, Mac OS) or command prompt (Windows - just search for cmd)
   2. Type `python3 --version`. You should get: `Python 3.8.6`
   3. Otherwise type `python --version`. You should get: `Python 3.8.6`
   4. Restart your machine

## Install Jupyter
1. Open a terminal/command prompt 
2. Install jupyter typing `python3 -m pip install jupyterlab`
   * _NOTE: Use either `python3` or `python` according to step 4 above_
3. [Optional] Update pip if a warning is provided typing `python3 -m pip install --upgrade pip`
<!--4. [Optional] It is convenient to install ipykernel and to add a new kernel for this course
   1. `python3 -m pip install ipykernel`
   2. `python3 -m ipykernel install --user --name=env_IPDPP_GSSI2021`
   * _NOTE: This will help you maintaining a clean Python installation_-->
4. [Optional] If you want to improve the usability of the editor, e.g. by adding an automatic Table of Contents, install [node.js](https://nodejs.org/it/download/). In class I will tell you how to enable this functionality

### 5.[Optional] Install the Virtual Env and IPyKernel
It is convenient to install ipykernel and to add a new kernel for this course. This will help you maintaining a clean Python installation
This will help you maintaining a clean Python installation
1.	Open a terminal/command prompt
2.	Go to the project directory typing `cd the/project/directory`
3.	Inside this folder create a new virtual environment:
`python -m venv  env_ipdpp_gssi2021`
4.	Then activate it:
    -	Unix: `source env_ipdpp_gssi2021/bin/activate`
    -	Windows: `env_ipdpp_gssi2021\Scripts\activate`
5.	Now, from inside the environment install ipykernel using pip:
pip install ipykernel
6.	And now install a new kernel:
`ipython kernel install --user --name=env_ipdpp_gssi2021`
7.	Deactive the virtual environment
    -	Unix: `source env_ipdpp_gssi2021/bin/deactivate`
    -	Windows: `env_ipdpp_gssi2021\Scripts\deactivate.bat`

At this point, you can start `jupyter lab`, create a new notebook and select the kernel that lives inside your environment.


## Test your system
1. Open a terminal/command prompt
2. Launch jupyter typing `jupyter-lab`
3. A web browser should open showing something like
![A screenshot of jupyter](https://github.com/andrea-vandin/IntroToPython20192020/raw/master/jupyterlab.png)
4. Click on the Python logo with name env_IPDPP_GSSI2021 (or on the one named Python 3)
5. Next to '[ ]:' type `print('Hello, world!')`
![Hello, world!](https://github.com/andrea-vandin/IntroToPython20192020/raw/master/HelloWorldBefore.png)
6. Click on the Run icon (the gray triangle above the editor). You should get:
![Hello, world!](https://github.com/andrea-vandin/IntroToPython20192020/raw/master/HelloWorldAfter.png)

--- 
## Install KNIME Analytics Platform
1. Go to https://www.knime.com/downloads/download-knime
2. Select the KNIME version for your computer:
    * Mac
    * Windows – 32 or 64 bit
    * Linux
3. Download archive and extract the file, or download installer package and run it
4. Start KNIME Analytics Platform
* Use the shortcut created by the installer, or go to the installation directory and launch KNIME via the knime.exe

*Note: The workspace is the folder/directory in which workflows (and potentially data files) are stored for the current KNIME session.*

## Configuring KNIME
1. **Install the KNIME Python Integration.**
In KNIME Analytics Platform, go to File → Install KNIME Extensions. The *KNIME Python Integration* can be found under KNIME & Extensions or by entering Python Integration into the search box. Restart KNIME if necessary.

2. **Find working Python environment used for the Jupyter notebooks**
    - Launch jupyter 
    - Click on the Python logo with name env_IPDPP_GSSI2021 (or on the one named Python 3)
    - Next to '[ ]:' type:<br /> 
     `import sys` <br />
     `sys.executable`

![Find Python](https://github.com/EMbeDS-education/IPDPP-GSSI-20202021/blob/main/wiki/knime_find_python.png)

3. **Configure Python environment**
In KNIME go to"File→Preferences→KNIME→Python":
   - select *Python 3* by default
   - select *Manual* as Python environment configuration
   - set the path to Python 3 used for the Jupyter notebooks

![Set Python](https://github.com/EMbeDS-education/IPDPP-GSSI-20202021/blob/main/wiki/knime_set_python.png)