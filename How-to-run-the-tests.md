## Table of Contents  
[Requirements ](#requiremets)  
[ - Windows ](#windows)  
[ - Linux ](#linux)     
[ - UI web](#Steps)

[Steps ](#steps)   
[1. Clone repository](#clonerepo)  
[2. Create virtual environment ](#createvirtualenv)  
[3. Install requirements ](#installrequirements)  
[4. Remove new_us.txt](#fileremoved)  
[5. Warning](#warning)  
[6. Auto register users](#autoreg)
[7. Run main](#runmain)  

# Requeriments
### Windows
- [winget](https://learn.microsoft.com/en-us/windows/package-manager/winget/#install-winget)
- [Python 3.11](https://www.python.org/downloads/release/python-3112/)
- [Git](https://git-scm.com/download/win)
- [Docker Desktop](https://docs.docker.com/desktop/install/windows-install/)

### Linux
- Python 3.11
- [Git](https://git-scm.com/download/linux)
- [Docker Engine](https://docs.docker.com/engine/install/ubuntu/) (Docker Desktop optional)

### Banking API
In order to run the unit-test, it is essential to mount and built the project [Banking API](https://github.com/bc-lt-at-fs-03-devops/banking-api.git).
- [Setup Banking API](https://github.com/bc-lt-at-fs-03-devops/banking-api/wiki/Setup)

# Steps

<a name="clonerepo"/>  

1. **Clone repository** 
    
   ```console
   git clone git@github.com:bc-lt-at-fs-03-devops/banking-web-ui.git
   ```

<a name="createvirtualenv"/>  

2. **Create a virtual environment (python 3.11)**

   - **Windows**

   ```console  
   # Install pip
   py -m pip install --upgrade pip
   py -m pip --version
  
   # Install virtualenv
   py -m pip install --user virtualenv
   
   # Define python version 3.11
   py -3.11 -m venv c:\path\to\wherever\you\want\it
   
   # Activate virtualenv
   .\env\Scripts\activate
   
   # Confirm you are in the virtualenv
   where python
   ``` 
 
   - **Linux (Ubuntu)** 

   ```console
   # Update package lists
   sudo apt update

   # Add the deadsnakes repository
   sudo add-apt-repository ppa:deadsnakes/ppa
  
   # Install Python 3.11
   sudo apt install python3.11
  
   # Install the venv package for Python 3.11
   sudo apt install python3.11-venv

   # Make a folder for venv virtual environments
   mkdir ~/.venvs
  
   # Create a new venv virtual environment with Python 3.11 in it
   python3.11 -m venv ~/.venvs/my-venv-name
  
   # Activate the new venv
   source ~/.venvs/my-venv-name/bin/activate
   ```

<a name="installrequirements"/>

3. **Install requirements**
   ```console
   pip install -r requirements.txt
   ```
<a name="fileremoved"/>

4. **Check that the file new_us.txt is removed**
   ```console
   rm -rf data/new_us.txt
   ```

<a name="warning"/>

5. **Warning** at this point the API is needed to be ON.

<a name="autoreg"/>

6. **Run the auto upload users**
   ```console
   python utils/auto_reg.py
   ```

<a name="runmain"/>

7. **Run Coverage**
   ```console
   coverage run -m pytest
   ```