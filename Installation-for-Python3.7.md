This guide is only for running mac_apt from source code using Python 3.7 (32/64bit). 

# Windows

### Installing code dependencies:
Use pip to install these dependencies. On windows, this will be found under your **python_install_folder\Scripts\pip.exe** Run the following command


`pip install biplist tzlocal construct==2.8.10 xlsxwriter plistutils kaitaistruct lz4`

### Installing compiled dependencies:
Navigate to the /Libraries_For_Windows folder of the source code. In this folder navigate to the the **32bit_py37** or **64bit_py37** folder depending on whether you have 32 or 64 bit version of python. (Default installation on windows gets you 32 bit python) There are instructions contained in the Readme.txt file in that folder if you need more guidance. Copy all .pyd files contained in the chosen folder to your **<Python37_install_folder>\Lib\site-packages** folder. 

Some of the dlls may have a VC++ dll dependency, so you may need to download and install [Microsoft Visual C++ 2015 Redistributable package](https://www.microsoft.com/en-in/download/details.aspx?id=48145).

# Linux & Mac
.. Incomplete .. To be updated soon ..

`sudo apt update`
`sudo apt install python3-pip automake`
  
`pip3 install biplist tzlocal construct==2.8.10 xlsxwriter plistutils kaitaistruct lz4`

### Build, compile and Install pylzfse (tested on ubuntu 14.04 32bit & 16.04 64bit)

    git clone --recursive https://github.com/ydkhatri/pylzfse
    cd pylzfse
    python3 setup.py build
    sudo python3 setup.py install

### Installing pytsk
Install pytsk3 version 20170802, the later versions are not fully tested and known to have issues with mac_apt.

`sudo pip3 install pytsk3==20170802`

### Installing pyewf

Install zlib and bzip2 for pyewf
`sudo apt-get install libbz2-dev zlib1g-dev`

Download libewf-20140807.tar.gz from [[https://github.com/libyal/libewf-legacy/releases]]  
Unzip and compile:

    ./configure --enable-python
    make
    sudo make install
    sudo ldconfig


Install pyewf 20140807 from source. Copy pyewf.* to your python3 dir.  sudo make install did not copy to the right location. 
`cp /usr/local/lib/python3/dist-packages/pyewf* ~/.local/lib/python3.7/site-packages/`

Install pyvmdk from source. Will need to copy files as above.



