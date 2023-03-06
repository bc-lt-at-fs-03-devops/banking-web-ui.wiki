## Table of Contents  
[Requirements ](#requiremets)  
[ - Windows ](#windows)  
[ - Linux ](#linux)     
[ - UI web](#Steps)

[Steps ](#steps)   
[1. Clone repository](#clonerepo)  
[2. Create virtual environment ](#createvirtualenv)  
[3. Install requirements ](#installrequirements)  
[4. Run main](#runmain)  

# Requeriments
### Windows
- [winget](https://learn.microsoft.com/en-us/windows/package-manager/winget/#install-winget)
- [Python 3.11](https://www.python.org/downloads/release/python-3112/)
- [Git](https://git-scm.com/download/win)
- [Docker Desktop](https://docs.docker.com/desktop/install/windows-install/)
- Preguntar a Caleb si poner algo sobre la api

### Linux
- Python 3.11
- [Git](https://git-scm.com/download/linux)
- [Docker Engine](https://docs.docker.com/engine/install/ubuntu/) (Docker Desktop optional)
- Preguntar a Caleb si poner algo sobre la api

### Banking API
In order to have this project running, it is essential to mount and built the project [Banking API](https://github.com/bc-lt-at-fs-03-devops/banking-api.git).
- [Setup Banking API](https://github.com/bc-lt-at-fs-03-devops/banking-api/wiki/Setup)
<!---
# Database

SQLite is a lightweight, open-source, self-contained, and serverless relational database management system. It is widely used in applications that require a local data store and do not need the full functionality of a client-server database management system.

## Getting Started

To get started with SQLite, you can download the latest version from the [official website](https://www.sqlite.org/download.html).
-->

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

<a name="runmain"/>

4. **Run main.py**
   ```console
   python main.py
   ```
