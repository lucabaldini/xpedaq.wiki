### Prerequisites
You will need the Qt 4 libraries as well as the USB development libraries, i.e.

    sudo apt-get install qt4-dev-tools libusb-dev

on Debian/Ubuntu and

    sudo dnf install qt-devel libusb-devel

on Fedora/RedHat.

### Getting the code
Clone the repository in your favourite folder

    git clone  git@github.com:lucabaldini/xpedaq.git

(You might need to exchange the ssh keys with the github server.)

### Compiling the code
In order to compile the code you will first need to create soft links to the specific QuickUsb libraries

    cd quickusb-2.15.2/linux/lib/$(uname -m)
    ln -s libquickusb.so.2.15.2 libquickusb.so
    cd -

and then you're ready for the actual compilation:

    qmake-qt4
    make

At run time you will need to setup some environment

    export XPOL_DAQ_ROOT=path_to_the_parent_folder/xpedaq/
    export XPOL_DAQ_LOG=$XPOL_DAQ_ROOT/log
    export LD_LIBRARY_PATH=$XPOL_DAQ_ROOT/quickusb-2.15.2/linux/lib/$(uname -m):$LD_LIBRARY_PATH

(change the `path_to_the_parent_folder` thing according to where you cloned the repository.)