This page explains how to install Python and an editor for 'jupyter notebooks'
- Where a notebook is a collection of code and presentation material

You have four options:

0. Do not install anything, and you Google colab
1. __Install the open source free and standalone desktop application by Microsoft: Visual Studio Code [SUGGESTED]__
2. Install the open source free and standalone desktop application for JupyterLab Desktop that already includes a Python environment:
2. Manually install Python and Jupyterlab __[DEPRECATED]__. 

## Do not install anything, use Google Colab (Option 0)
> You don't need any installation if you only use Colab<br/>
> Used Jupyter notebooks will be made available with suitable links 
> - [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/notebooks/intro.ipynb)

## Install Visual Studio Code (Option 1 - SUGGESTED)
1. Visit the download page of Visual Studio Code https://code.visualstudio.com/Download
1. Download and install the right distribution
1. Open Visual Studio Code, 
   1. Click on Extensions (the for squares in the picture), write `@recommended:languages` (with no spaces before and after) 
      - ![Install python and jupyter support](https://github.com/EMbeDS-education/IProML-GSSI-20232024/raw/main/InstallVisualStudioCode.png)
   1. Install both Python and Jupyter extensions
   1. You may also want to install also these extensions ;)
      - GitHub Copilot
      - GitHub Copilot chat
      - This will make your editor integrated with Microsoft Copilot to
        - Generate code based on comments
        - Explain code
        - Debug and clean code, etc
        - __[Read here for further details](https://code.visualstudio.com/docs/copilot/overview)__
   1. _[Optional - but highly suggested] It is convenient to install ipykernel and to add a new _kernel_ for this course. This will help you maintaining a clean Python installation_
        - Click on Select Kernel in the top right of Visual Studio Code. Pick Select Another Kernel, Python Environments, Create Python Environment, Venv .... 
        - Now pick the suggested Python installation. A virtual environment .venv should be installed. Now you can select it by clicking again in Select Another Kernel, Select a Python Environment, and pick .venv
           - If no Python installation is suggested: then you it is likely that you do not have a python installation in your environment, and you should install it 
              - From here https://www.python.org/downloads/ 
              - __In this course we used 3.14.0__


### Test your system - Case Visual Studio Code
1. Open Visual Studio Code, 
2. Click on `New File`, and select `Jupyter Notebook`. This will create a new file `.ipynb`
   - ![A screenshot of VSC](https://raw.githubusercontent.com/EMbeDS-education/OCP_Python4Finance2025/main/vsc.png)

2. Write `print('Hello, World!')` in the first cell of the notebook as shown in the screenshot below.
3. Click on the _play_ triangle on the left of the cell, and select `Select Another Kernel`, and then `Python environments` and pick one from the obtained list (e.g., Python 3.x.yy)
4. The python command will be executed printing `Hello, World` after the cell  
   - ![A screenshot of VSC after execution](https://raw.githubusercontent.com/EMbeDS-education/OCP_Python4Finance2025/main/vscExecuted2.png)

