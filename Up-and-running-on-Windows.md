IMPORTANT: in order to run the DAQ you will need the correct version of the QuickUsb library installed on the machine. (If you see a `0xc00007b` error popping up while trying to start the main GUI this is probably the issue.)

### Download a tag (user)

You can download a compressed archive with your favourite version of xpedaq at https://github.com/lucabaldini/xpedaq/releases (if you are not planning on developing the code this is the simplest---go ahead and skip the next section).

### Clone the repository (developer)

In order to be able to participate to the package development (e.g., commit modifications to the code) you will need the Git version control system. Download the git installer from https://git-scm.com/ and run it. (The default choiches should be ok.)

Git comes with a nice shell that can be used to issue Git commands as if you were working under Linux. You start the shell bu selecting `Git->Git bash` in the start menu. `cd` into your favorite folder and 

    git clone git@github.com:lucabaldini/xpedaq.git

If you get an error message like

    Permission denied (publickey).
    fatal: Could not read from remote repository.

    Please make sure you have the correct access rights
    and the repository exists.

that means that you have to exchange the ssh keys with github. There are detailed instructions at https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/

### Install Mingw and Qt

Download the MinGw tarball (mind that the MinGw and Qt versions have to match with each other, so if you're unsure just pick the links provided in this page) at http://downloads.sourceforge.net/project/mingw-w64/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/4.8.2/threads-posix/dwarf/i686-4.8.2-release-posix-dwarf-rt_v3-rev3.7z?r=&ts=1461662807&use_mirror=heanet and unpack it in

    C:\mingw32

Download and install the open-source Qt installer for Windows with mingw at https://download.qt.io/archive/qt/4.8/4.8.6/qt-opensource-windows-x86-mingw482-4.8.6-1.exe

You will also need to do a minimum of environment setup, namely add to the `PATH` environmental variable the following locations

    C:\Qt\4.8.6\bin
    C:\mingw32\bin

### Compile and run xpedaq

Then run `qmake` and compile

    qmake.exe
    make.bat

Assuming that everything goes fine, at this point you should have all the executables in the `bin` subfolder of the package. Before you can actually run any of them, you will have to export the `XPEDAQ_ROOT` environmental variable and have it pointing to the folder where the package is installed.

The first time you run the software you will also have to create a copy of `stationId.cfg.sample` into  `stationId.cfg` and edit it by hand.


