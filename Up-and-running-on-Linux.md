### Prerequisites
You will need the Qt 4 libraries as well as the USB development libraries, i.e.

    sudo apt-get install qt4-dev-tools libusb-dev

on Debian/Ubuntu and

    sudo dnf install qt-devel ibusb-devel

on Fedora/RedHat.

### Getting the code
Clone the repository in your favorite folder

    git clone  git@github.com:lucabaldini/xpedaq.git

(You might need to exchange the ssh keys with the github server.)

### Compiling the code
Compile the code

    qmake-qt4
    make