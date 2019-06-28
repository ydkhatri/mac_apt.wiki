This guide is only for running mac_apt from source code using Python 3.7 (32/64bit). 

# Windows

### Installing code dependencies:
Use pip to install these dependencies. On windows, this will be found under your **python_install_folder\Scripts\pip.exe** Run the following command


`pip install biplist tzlocal construct==2.8.10 xlsxwriter plistutils kaitaistruct pkipplib lz4`

### Installing compiled dependencies:
Navigate to the /Libraries_For_Windows folder of the source code. In this folder navigate to the the **32bit_py37** or **64bit_py37** folder depending on whether you have 32 or 64 bit version of python. (Default installation on windows gets you 32 bit python) There are instructions contained in the Readme.txt file in that folder if you need more guidance. Copy all .pyd files contained in the chosen folder to your **<Python37_install_folder>\Lib\site-packages** folder. 

Some of the dlls may have a VC++ dll dependency, so you may need to download and install [Microsoft Visual C++ 2015 Redistributable package](https://www.microsoft.com/en-in/download/details.aspx?id=48145).

# Linux & Mac
..To be updated soon..
