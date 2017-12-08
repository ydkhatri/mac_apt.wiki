The following platforms have been tested - Windows and Linux.
The project is currently only 32-bit python 2.7 compatible.

## Windows

### Installing pytsk & pyewf dependencies:
Download and run pytsk and pyewf installers from:
[[https://github.com/log2timeline/l2tbinaries/tree/master/win32]]

The files will be named pytsk3-xxxx.win32-py2.7.msi & pyewf-xxxx.win32-py2.7.msi

### Install other dependencies:
`pip install biplist tzlocal construct xlsxwriter enum34 kaitaistruct pkipplib`

Copy lzfse.pyd found in the /lzfse_dll folder of this project into your **Python27\Lib\site-packages** folder. This is a pre-compiled 32 bit dll used to decompress lzvn/lzfse compressed files on HFS+/APFS. If you wish to compile this yourself, get the source from [Pylzfse](https://github.com/ydkhatri/pylzfse)

## Linux (Debian/Ubuntu)
Update your package manager first using `sudo apt-get update`

### Build, compile and Install pylzfse (tested on ubuntu 14.04 32bit)

    sudo apt-get install git
    sudo apt-get install python-dev
    git clone --recursive https://github.com/ydkhatri/pylzfse
    cd pylzfse
    python setup.py build
    sudo python setup.py install

### Installing tsk and pytsk
Download pytsk3-xxxx.tar.gz from [[https://github.com/py4n6/pytsk/releases]]
Unzip it, then build and install:

    python setup.py build
    sudo python setup.py install
### Installing biplist, tzlocal, xlsxwriter & construct

`sudo pip install biplist tzlocal construct xlsxwriter enum34 kaitaistruct pkipplib`


### Installing pyewf

Install zlib and bzip2 for pyewf
`sudo apt-get install libbz2-dev zlib1g-dev`

Download libewf from [[https://github.com/libyal/libewf/releases]]
Unzip and compile:

    ./configure --enable-python
    make
    sudo make install
    sudo ldconfig

## Possible run-time Errors

### Sqlite
On Windows, if you have an old installation of Python2.7, you may not have the latest sqlite library. It is recommended to update your version of sqlite3.dll to the latest one, go to: [[https://sqlite.org/download.html]]. Download and copy the sqlite3.dll file to the DLLs folder inside your python installation folder. Replace the old file with new one.

### Enum
If you get an error regarding enum (‘No module named enum’ or ‘cannot import name IntEnum’), then run the following-  
For Linux:  
`sudo pip install --upgrade enum34`  
For Windows:  
`pip install --upgrade enum34`
