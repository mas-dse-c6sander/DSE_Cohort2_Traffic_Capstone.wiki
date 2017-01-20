# Python Configuration Control
If you are using python.org's distribution, follow the `virtualenv` instructions.  If you are using an anaconda installation, follow the `anaconda` instructions.

* [virtualenv (python.org)](#virtualenv)
* [anaconda](#anaconda)

To confirm the distribution.  If python.org distribution you'll see something like the following
```bash
python --version
Python 2.7.13
```
If you're using anaconda you'll see something like
```bash
python --version
Python 2.7.12 :: Anaconda 2.5.0 (x86_64)
```
# Virtualenv
A virtualenv is a way to manage your PYTHONPATH and packages.  It's a way to allow you to organize separate locations for python packages that can use different python versions. It basically creates a series of scripts that will help you "enter" and "exit" this environment.  However, the way it is built is dependent upon the location of the virtualenv so you can't "move" a virtualenv as it will cause the paths to break.

## Install virtualenv
```bash
pip install virtualenv
```

## Create a virtualenv
go to a directory where you are going to keep your virtualenv.  virtualenv's should not be checked into source control and are usually named "venv" or ".venv" but can be named anything.  Please note if you use a ".venv" then unless you do a "ls -al" you will not see the folder with the virtualenv in it.
```bash
virtualenv <name>
```

## enter a virtualenv
```bash
source <virtualenv name>/bin/activate
```
Note: you're shell will prepend the virtualenv name to your prompt

## exit a virtualenv
```bash
deactivate
```

## "Control" your environment
```bash
pip freeze > requirements.txt
```

## install the environment from the file
```bash
pip install -r requirements.txt
```

## Example of creating/using/deactivating a virtualenv
In this example I will create a virtualenv, then verify nothing is really it in via pip list.
Next I will install ipython and then show the format that will get put to a requirements.txt file and then install the items in the requirements.txt.  Of course in this scenario everything is installed so it's good to go.

```bash
bohr:tmp bohr$ virtualenv venv
New python executable in venv/bin/python
Installing setuptools, pip, wheel...done.
bohr:tmp bohr$ source venv/bin/activate
(venv)bohr:tmp bohr$ pip list
pip (7.1.2)
setuptools (18.2)
wheel (0.24.0)
You are using pip version 7.1.2, however version 9.0.1 is available.
You should consider upgrading via the 'pip install --upgrade pip' command.
(venv)bohr:tmp bohr$ pip install ipython
Collecting ipython
  Using cached ipython-5.1.0-py2-none-any.whl
Collecting pygments (from ipython)
  Using cached Pygments-2.1.3-py2.py3-none-any.whl
Collecting pickleshare (from ipython)
  Using cached pickleshare-0.7.4-py2.py3-none-any.whl
Collecting simplegeneric>0.8 (from ipython)
Collecting appnope (from ipython)
  Using cached appnope-0.1.0-py2.py3-none-any.whl
Collecting backports.shutil-get-terminal-size (from ipython)
  Using cached backports.shutil_get_terminal_size-1.0.0-py2.py3-none-any.whl
Collecting traitlets>=4.2 (from ipython)
  Using cached traitlets-4.3.1-py2.py3-none-any.whl
Collecting setuptools>=18.5 (from ipython)
  Using cached setuptools-32.3.1-py2.py3-none-any.whl
Collecting decorator (from ipython)
  Using cached decorator-4.0.10-py2.py3-none-any.whl
Collecting pexpect (from ipython)
  Using cached pexpect-4.2.1-py2.py3-none-any.whl
Collecting prompt-toolkit<2.0.0,>=1.0.3 (from ipython)
  Using cached prompt_toolkit-1.0.9-py2-none-any.whl
Collecting pathlib2 (from ipython)
  Using cached pathlib2-2.2.0-py2.py3-none-any.whl
Collecting six (from traitlets>=4.2->ipython)
  Using cached six-1.10.0-py2.py3-none-any.whl
Collecting enum34 (from traitlets>=4.2->ipython)
  Using cached enum34-1.1.6-py2-none-any.whl
Collecting ipython-genutils (from traitlets>=4.2->ipython)
  Using cached ipython_genutils-0.1.0-py2.py3-none-any.whl
Collecting ptyprocess>=0.5 (from pexpect->ipython)
  Using cached ptyprocess-0.5.1-py2.py3-none-any.whl
Collecting wcwidth (from prompt-toolkit<2.0.0,>=1.0.3->ipython)
  Using cached wcwidth-0.1.7-py2.py3-none-any.whl
Collecting scandir (from pathlib2->ipython)
Installing collected packages: pygments, six, scandir, pathlib2, pickleshare, simplegeneric, appnope, backports.shutil-get-terminal-size, decorator, enum34, ipython-genutils, traitlets, setuptools, ptyprocess, pexpect, wcwidth, prompt-toolkit, ipython
  Found existing installation: setuptools 18.2
    Uninstalling setuptools-18.2:
      Successfully uninstalled setuptools-18.2
Successfully installed appnope-0.1.0 backports.shutil-get-terminal-size-1.0.0 decorator-4.0.10 enum34-1.1.6 ipython-5.1.0 ipython-genutils-0.1.0 pathlib2-2.2.0 pexpect-4.2.1 pickleshare-0.7.4 prompt-toolkit-1.0.9 ptyprocess-0.5.1 pygments-2.1.3 scandir-1.4 setuptools-32.3.1 simplegeneric-0.8.1 six-1.10.0 traitlets-4.3.1 wcwidth-0.1.7
You are using pip version 7.1.2, however version 9.0.1 is available.
You should consider upgrading via the 'pip install --upgrade pip' command.
(venv)bohr:tmp bohr$ pip freeze
appnope==0.1.0
backports.shutil-get-terminal-size==1.0.0
decorator==4.0.10
enum34==1.1.6
ipython==5.1.0
ipython-genutils==0.1.0
pathlib2==2.2.0
pexpect==4.2.1
pickleshare==0.7.4
prompt-toolkit==1.0.9
ptyprocess==0.5.1
Pygments==2.1.3
scandir==1.4
simplegeneric==0.8.1
six==1.10.0
traitlets==4.3.1
wcwidth==0.1.7
wheel==0.24.0
You are using pip version 7.1.2, however version 9.0.1 is available.
You should consider upgrading via the 'pip install --upgrade pip' command.
(venv)bohr:tmp bohr$ pip freeze > requirements.txt
You are using pip version 7.1.2, however version 9.0.1 is available.
You should consider upgrading via the 'pip install --upgrade pip' command.
(venv)bohr:tmp bohr$ pip install -r requirements.txt 
Requirement already satisfied (use --upgrade to upgrade): appnope==0.1.0 in ./venv/lib/python2.7/site-packages (from -r requirements.txt (line 1))
Requirement already satisfied (use --upgrade to upgrade): backports.shutil-get-terminal-size==1.0.0 in ./venv/lib/python2.7/site-packages (from -r requirements.txt (line 2))
Requirement already satisfied (use --upgrade to upgrade): decorator==4.0.10 in ./venv/lib/python2.7/site-packages (from -r requirements.txt (line 3))
Requirement already satisfied (use --upgrade to upgrade): enum34==1.1.6 in ./venv/lib/python2.7/site-packages (from -r requirements.txt (line 4))
Requirement already satisfied (use --upgrade to upgrade): ipython==5.1.0 in ./venv/lib/python2.7/site-packages (from -r requirements.txt (line 5))
Requirement already satisfied (use --upgrade to upgrade): ipython-genutils==0.1.0 in ./venv/lib/python2.7/site-packages (from -r requirements.txt (line 6))
Requirement already satisfied (use --upgrade to upgrade): pathlib2==2.2.0 in ./venv/lib/python2.7/site-packages (from -r requirements.txt (line 7))
Requirement already satisfied (use --upgrade to upgrade): pexpect==4.2.1 in ./venv/lib/python2.7/site-packages (from -r requirements.txt (line 8))
Requirement already satisfied (use --upgrade to upgrade): pickleshare==0.7.4 in ./venv/lib/python2.7/site-packages (from -r requirements.txt (line 9))
Requirement already satisfied (use --upgrade to upgrade): prompt-toolkit==1.0.9 in ./venv/lib/python2.7/site-packages (from -r requirements.txt (line 10))
Requirement already satisfied (use --upgrade to upgrade): ptyprocess==0.5.1 in ./venv/lib/python2.7/site-packages (from -r requirements.txt (line 11))
Requirement already satisfied (use --upgrade to upgrade): Pygments==2.1.3 in ./venv/lib/python2.7/site-packages (from -r requirements.txt (line 12))
Requirement already satisfied (use --upgrade to upgrade): scandir==1.4 in ./venv/lib/python2.7/site-packages (from -r requirements.txt (line 13))
Requirement already satisfied (use --upgrade to upgrade): simplegeneric==0.8.1 in ./venv/lib/python2.7/site-packages (from -r requirements.txt (line 14))
Requirement already satisfied (use --upgrade to upgrade): six==1.10.0 in ./venv/lib/python2.7/site-packages (from -r requirements.txt (line 15))
Requirement already satisfied (use --upgrade to upgrade): traitlets==4.3.1 in ./venv/lib/python2.7/site-packages (from -r requirements.txt (line 16))
Requirement already satisfied (use --upgrade to upgrade): wcwidth==0.1.7 in ./venv/lib/python2.7/site-packages (from -r requirements.txt (line 17))
Requirement already satisfied (use --upgrade to upgrade): wheel==0.24.0 in ./venv/lib/python2.7/site-packages (from -r requirements.txt (line 18))
Requirement already satisfied (use --upgrade to upgrade): setuptools>=18.5 in ./venv/lib/python2.7/site-packages (from ipython==5.1.0->-r requirements.txt (line 5))
You are using pip version 7.1.2, however version 9.0.1 is available.
You should consider upgrading via the 'pip install --upgrade pip' command.
(venv)bohr:tmp bohr$ deactivate 
bohr:tmp bohr$ 
```

# Anaconda
Anaconda provides it's own mechanism for setting up virtual environments.  Unfortunately, I don't think the specification files are compatible between `virtualenv` and Anaconda's environments.

For all the following code, we assume the environment will be named `capstone`.

## Installation
The virtual environment commands are part of anaconda, so no installation is necessary.

## Create Virtual Environment
To create a new environment, use:
```
conda create -n capstone python=2.7 anaconda
```
## Activate/Use Virtual Environment
To activate this environment, use:
```
source activate capstone
```
Once activated, the command prompt will change:
```
systemname:mydirectory username$ source activate capstone
(capstone) systemname:mydirectory username$
```

## Deactivate/Exit Virtual Environment
To deactivate this environment, use:
```
source deactivate capstone
```

## Install Package to Virtual Environment
To install a package in this environment, use:
```
conda install -n capstone [package]
```

## Delete Virtual Environment
To remove this environment, use:
```
conda remove -n capstone --all
```

## List Virtual Environments
To list environments, use:
```
conda info –e
```

## Export Specification (packages)
To export the virtual environment spec, use:
```
conda env export > environment.yml
```
## To create a conda environment based upon the exported environment.yml
```
conda env create -f path/to/environment.yml
```