The following notes provide some guidance for installing Python and other packages that tacl depends on. Once Python is installed, the best approach is to run `pip install tacl`, which will install tacl and its Python dependencies; where there is some problem with that, hopefully these notes will be useful.

# Mac OS X

The following instructions were provided by a Mac OS X user (using 10.9).

1. Download and unpack the tacl code at https://github.com/ajenhl/tacl/archive/master.zip
1. Install the latest version of MacPorts: https://www.macports.org/install.php
1. Install Xcode and the Xcode Command Line Tools.

In a Terminal, run the following:

1. `sudo xcodebuild -license` (agree to Xcode license)
1. `sudo port selfupdate` (update MacPorts, if it is an old installation)
1. `sudo port install python34` (install Python3.4 via MacPorts)
1. `sudo port select --set python python34` (set Python3.4 as the default version)
1. `sudo port install py34-lxml` (install lxml)
1. `sudo port install py34-pandas` (install pandas)
1. `sudo port install py34-biopython` (install biopython)
1. `sudo port install py34-six` (install six, due to the MacPorts version of dateutils not pulling in this requirement)
1. `cd [directory where tacl was unpacked to]`
1. `sudo python setup.py install` (install tacl)
1. `tacl -h` (get the main tacl help)

If the last step produces an error that the tacl command was not found, this is likely due to its location not being in the PATH environment variable. Look for a line such as "copying build/scripts-3.4/tacl -> /opt/local/Library/Frameworks/Python.framework/Versions/3.4/bin" in the output of the "sudo python setup.py install" command; the destination directory listed there needs to be added to the PATH. This can be done by following the instructions at http://www.tech-recipes.com/rx/2621/os_x_change_path_environment_variable/. After that is done (and remember that you need to reload your .profile, or open a new Terminal, first), `tacl -h` should print out the basic usage information for tacl, and you are ready to start using the program!

# Windows

1. Download and install the latest version of Python 3 from http://www.python.org/. If your system is 64-bit, note that the default installer is 32-bit; a 64-bit version is also available from the website with a little digging. During installation, select the "Add python.exe to Path" feature to be installed.

1. Check whether http://biopython.org/ has precompiled binaries for your version of Python and processor (32-bit or 64-bit). If so, download and install that, after installing its dependencies, as documented on that site. You may be directed to http://www.lfd.uci.edu/~gohlke/pythonlibs/. If you are unable to find suitable installers, then unfortunately you will need to delve into installing some form of Visual Studio 2010 in order to be able to build the packages from source. The details of this are too variable to track here.

1. Check whether https://pypi.python.org/pypi/lxml or http://www.lfd.uci.edu/~gohlke/pythonlibs/ has precompiled binaries of lxml suitable for your version of Python and processor.

1. Open a shell window (`cmd`).

1. Run `pip install tacl`.