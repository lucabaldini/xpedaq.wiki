### Clone the repository

You will need the Git version control system. Download the git installer from https://git-scm.com/ and run it. (The default choiches should be ok.)

Git comes with a nice shell that can be used to issue Git commands as if you were working under Linux. You start the shell bu selecting `Git->Git bash` in the start menu. `cd` into your favorite folder and 

    git clone git@github.com:lucabaldini/xpedaq.git

If you get an error message like

    Permission denied (publickey).
    fatal: Could not read from remote repository.

    Please make sure you have the correct access rights
    and the repository exists.

that means that you have to exchange the ssh keys with github. There are detailed instructions at https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/

### Install Mingw and Qt

Start by downloading and installing the open-source Qt installer for Windows with mingw, e.g., https://download.qt.io/archive/qt/4.8/4.8.5/qt-win-opensource-4.8.5-mingw.exe

